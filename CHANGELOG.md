# CHANGELOG

All notable changes to ReefStake Underwriting are documented here.

---

## [2.4.1] - 2026-05-03

- Fixed a race condition in the NOAA SST polling loop that was occasionally causing duplicate payout calculations when thermal stress indices updated mid-cycle (#1337)
- Tightened up the Degree Heating Week threshold configuration UI — the old slider behavior was genuinely confusing and I kept getting support emails about it
- Minor fixes

---

## [2.4.0] - 2026-03-18

- Added support for Category 4/5 cyclone track cone ingestion from the Joint Typhoon Warning Center feed, which gets automatically factored into the parametric trigger scoring for Pacific-basin policyholders (#892)
- Regulatory disclosure filing now batches submissions when multiple marine park policies breach threshold within the same 6-hour window — the old behavior was filing one per event and at least one jurisdiction was complaining (#441)
- Reworked the ocean acidification trend weighting in the risk model; the previous coefficients were based on 2019 baseline data which was quietly making our Indo-Pacific quotes too cheap
- Performance improvements

---

## [2.3.2] - 2026-01-09

- Patched the bleaching alert digest emails so they correctly attribute SST anomalies to the right reef zone — there was a coordinate bucketing bug that had been misrouting alerts for the Coral Triangle segment since basically the 2.2.0 refactor (#808)
- Bumped the NOAA Coral Reef Watch API client to handle the new response envelope format they rolled out in December with zero notice

---

## [2.2.0] - 2025-09-22

- Fishing cooperative policy tier is now live — includes haul-loss parametric triggers linked to both thermal stress and acidification pH crossings, which required a pretty significant overhaul of the payout calculation engine (#731)
- Added a configurable lookback window for historical SST baseline comparisons; previously it was hardcoded to 30 years which was skewing risk scores for recently established monitoring stations
- Rewrote the regulatory disclosure template renderer to support multi-jurisdiction filings; the old system was essentially just a mail merge and it was starting to show (#619)
- Minor fixes