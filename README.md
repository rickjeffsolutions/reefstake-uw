# ReefStake Underwriting
> Finally, marine insurers can price coral bleaching events without crying into a spreadsheet at 2am

ReefStake pulls live NOAA thermal stress indices, cyclone track forecasts, and ocean acidification data into parametric insurance models for reef-adjacent resorts, fishing cooperatives, and marine park operators. When sea surface temperatures breach a configurable threshold, the platform auto-triggers payout calculations and files regulatory disclosures without a single human touching anything. This is essentially a Bloomberg Terminal for people whose assets can literally die from warm water.

## Features
- Parametric trigger engine with configurable SST thresholds per policy zone
- Ingests and normalizes data from 47 distinct NOAA coral reef watch stations in real time
- Native integration with Lloyd's of London's CLASS platform for direct syndicate disclosure filing
- Auto-generates regulator-ready PDF disclosures the moment a trigger condition is satisfied. Zero human in the loop.
- Full cyclone track cone modeling with probabilistic reef impact scoring per named storm

## Supported Integrations
NOAA CoralWatch API, Lloyd's CLASS, ReefBase Global, SwissRe Sigma DataStream, CoraliQ, ThermalEdge Marine, Salesforce Financial Services Cloud, MarineVault, OceanIQ Parametrics, Bloomberg Data License, AquaSync Pro, CIMS Regulatory Filing Network

## Architecture
ReefStake is built as a set of independently deployable microservices — ingestion, trigger evaluation, disclosure generation, and audit logging each run in isolated containers behind an internal event bus. All policy and trigger state is persisted in MongoDB, which handles the transactional integrity requirements of parametric payout logic without breaking a sweat. Redis stores the full historical thermal anomaly time series for each reef zone, going back twelve years. The frontend is a Next.js dashboard that I built in three weeks and I'm not sorry about any of the decisions I made.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.