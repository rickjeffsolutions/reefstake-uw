# ReefStake Underwriting — System Architecture

**Version:** 2.3.1 (doc is behind the actual build, probably 2.4.x now, ask Priya)
**Last updated:** 2026-05-28
**Owner:** platform team / Tomás

---

## Overview

ReefStake is a marine insurance underwriting platform that ingests satellite SST (sea surface temperature) data, bleaching probability indices, and historical claims to price coral bleaching coverage in near-realtime. The goal: actuaries stop crying into spreadsheets at 2am and instead cry at dashboards.

This doc covers the main data flow, service boundaries, and compliance zones. It is NOT the runbook. The runbook lives in Confluence and is already out of date.

---

## High-Level Architecture

```
[External Data Feeds]
        |
        v
  ┌─────────────────┐      ┌──────────────────────┐
  │  Ingestion Layer │ ───> │  Event Stream (Kafka) │
  └─────────────────┘      └──────────────────────┘
                                      |
              ┌───────────────────────┼──────────────────────┐
              v                       v                       v
    ┌─────────────────┐    ┌─────────────────────┐  ┌─────────────────┐
    │  SST Processor  │    │  Bleaching Risk Svc  │  │  Claims Ingest  │
    └─────────────────┘    └─────────────────────┘  └─────────────────┘
              \                       |                       /
               └───────────────> [Pricing Core] <───────────┘
                                      |
                            ┌─────────────────┐
                            │  Policy Engine  │
                            └─────────────────┘
                                      |
                            ┌─────────────────┐
                            │    API Gateway  │
                            └─────────────────┘
                                      |
                             [Broker Portal / UI]
```

This is a rough approximation. The actual topology has more hops. Renata drew the "real" version on a whiteboard in the Dublin office and I have a photo of it somewhere.

---

## Data Flows

### 1. Satellite SST Ingestion

NOAA Coral Reef Watch + Copernicus Marine push SST anomaly rasters every 24h (sometimes delayed, CR-2291 was entirely about this). We pull via scheduled job (`ingestion-worker`, runs 03:20 UTC because Karan said that's when NOAA batch export finishes).

Data lands in S3 (`rs-raw-sst-prod`), gets picked up by the ingestion listener, normalized into our internal grid schema (0.05° resolution), and published to the `sst.normalized` Kafka topic.

**NOTE:** The reprojection step currently uses EPSG:4326 → EPSG:3857 and there is a known ~3m edge distortion at high latitudes. Doesn't matter for coral (coral doesn't grow above 35° lat) but it will matter if we ever do Arctic fisheries. TODO: fix before Arctic expansion, which Tomás keeps saying is "next quarter."

### 2. Bleaching Risk Scoring

The `bleaching-risk-svc` subscribes to `sst.normalized` and applies our proprietary DHW (Degree Heating Weeks) model. Output is a per-grid-cell risk score [0.0, 1.0].

Model params are in `configs/bleaching_model_v4.yaml`. DO NOT use v3, it had a calibration bug that mispriced the 2024 GBR event by like 40%. JIRA-8827.

The scoring service also pulls in:
- ENSO phase index (NOAA monthly release, manually uploaded by whoever remembers — fix this, currently Bogdan does it on the 15th of each month, from his personal laptop, god help us)
- Historical bleaching polygons from our internal geo-db
- A "reef quality index" we compute from Reef Check survey data (updated annually)

Output topic: `risk.bleaching.scored`

### 3. Pricing Core

This is the heart of it. The pricing engine is a Rust service (`reef-pricer`) that:

1. Joins risk scores with the policy request payload
2. Applies reinsurance treaties (loaded from `treaty-config-svc`, which talks to a Postgres DB that Fatima owns, please don't touch it)
3. Runs the cat model (parametric + indemnity products handled differently — see `docs/cat_model.md` which Renata promised to write, she hasn't)
4. Returns a premium with confidence interval

The pricer is the only service that's allowed to write to the `pricing.decisions` topic. If you see another service writing there, something is very wrong.

Latency target: <800ms p99 for indicative quotes. We're currently at ~1.1s. JIRA-9104. It's the treaty join.

### 4. Policy Engine

Receives priced quotes from the broker API layer. Handles:
- Policy binding
- Endorsements
- Cancellations
- Renewal scheduling (cron-based, do not change the cron without telling Yusuf)

Writes to the `policies` Postgres schema (separate RDS instance from the treaty DB — yes this is intentional, compliance wants the audit boundary there).

---

## Compliance Boundary Annotations

THIS SECTION IS IMPORTANT. Read it before you touch anything in the `pii-zone`.

### Data Classification

| Zone | Label | What lives here |
|---|---|---|
| `raw-ingestion` | PUBLIC | Satellite data, public indices |
| `risk-compute` | INTERNAL | Derived scores, model outputs |
| `policy-data` | CONFIDENTIAL | Policyholder info, premium details |
| `claims-data` | SENSITIVE | Claims, loss history, litigation flags |

### Compliance Boundaries

**Lloyd's Delegated Authority requirements:** All pricing decisions must be auditable. The `pricing.decisions` Kafka topic is mirrored to our audit log store (immutable S3 + Athena). Retention: 7 years. Do not change this without telling legal.

**GDPR / data residency:** Policyholder PII (names, addresses, corporate registration numbers) must not leave the EU-WEST-1 region boundary. The `policy-data` zone services are deployed exclusively in eu-west-1. The SST pipeline runs in us-east-1 — that's fine because there's no PII there.

**Segregation of duties:** The underwriting API cannot directly read from `claims-data`. There's a claims summary service that sits at the boundary and returns only aggregated loss ratios to the pricer. If someone tries to route around this, it will break the Lloyd's audit. Ask me how I know. (JIRA-7701, it was a fun week.)

**SOC2 relevance:** Encryption in transit mandatory everywhere. Encryption at rest: KMS-managed in AWS for all CONFIDENTIAL and SENSITIVE zones. The `raw-ingestion` zone is AES-256 at rest but not KMS — this came up in the last audit and they accepted it. Revisit when we go for SOC2 Type II (scheduled Q4 2026 apparently).

---

## Service Dependencies

```
reef-pricer
  ├── treaty-config-svc (gRPC, sync)
  ├── bleaching-risk-svc (Kafka, async)
  ├── claims-summary-svc (REST, sync)
  └── geo-reference-db (Postgres, direct — I know, I know, #441)

bleaching-risk-svc
  ├── ingestion-worker (Kafka upstream)
  └── reef-quality-api (REST, external — SLA is "best effort", 실제로는 자주 죽음)

policy-engine
  ├── reef-pricer (REST, sync)
  ├── reinsurance-notify-svc (async, SQS)
  └── document-gen-svc (REST, sync — currently the single biggest source of latency complaints)
```

---

## Known Issues / Tech Debt

- The geo-reference-db direct connection from reef-pricer should go through a service. It's been like this since March 2024. Blocked on the data team agreeing on an API contract. (#441, still open, probably will be open when I retire)
- ENSO data loading is manual. I've asked three times. Bogdan volunteered but this needs to be a proper ETL job with alerting.
- `document-gen-svc` uses a third-party PDF rendering service that has... character. It goes down. Priya built a retry wrapper but it's not enough. We need a queue in front of it.
- Bleaching model v5 is in development. Do not deploy it to prod without talking to Tomás AND the actuarial team. There's a sign-off sheet somewhere. Ask Renata. // пока не трогай это

---

## Infrastructure

Kubernetes on EKS. Helm charts in `infra/helm/`. Terraform for everything else, in `infra/terraform/`. State is in S3 (`rs-tf-state-prod`) with DynamoDB locking.

CI/CD: GitHub Actions. On merge to `main`, staging deploys automatically. Prod requires manual promotion. **Do not merge directly to `main` from a feature branch without a PR review.** Yes this has happened. Yes it was me. No I don't want to talk about it.

---

## Questions

If something in this doc is wrong (likely) or out of date (definitely), ping me on Slack or open a PR. I'll review it eventually.

— Tomás