# CHANGELOG

All notable changes to NetPen Insure will be documented here.

---

## [2.4.1] - 2026-04-30

- Hotfix for mid-term repricer firing on stale sensor readings when the oceanographic feed drops and reconnects — was treating the reconnect timestamp as a new observation window and triggering threshold checks incorrectly. Caused some false repricing events in the Faroe Islands pilot. (#1337)
- Patched sea lice outbreak risk model to correctly weight temperature-salinity interaction terms at depths below 18m. Numbers were slightly off in cold-water cages, nothing catastrophic but it was bugging me.
- Minor fixes.

---

## [2.4.0] - 2026-03-14

- Added configurable lookback windows for storm surge probability calculations — underwriters can now specify 7, 14, or 30-day rolling baselines instead of being stuck with the hardcoded 10-day default that nobody liked. (#892)
- Reworked the policy threshold event queue to handle concurrent condition breaches without writing duplicate reprice jobs. Edge case but it was real and it was bad.
- Improved sensor feed ingestion pipeline to handle malformed NMEA depth records from older buoy hardware without crashing the whole feed processor.
- Performance improvements.

---

## [2.3.2] - 2025-11-08

- Fixed mortality exposure curve miscalculation when cage biomass estimates are updated mid-policy period. The running total wasn't being rebased correctly so premium delta calculations were drifting over long policy terms. (#441)
- Tightened up the insurer dashboard — threshold breach history now shows the actual oceanographic values that triggered the event, not just "threshold exceeded." Should have been there from day one honestly.

---

## [2.2.0] - 2025-07-22

- First production-ready release of the live sensor integration layer. Pulls from THREDDS/OPeNDAP endpoints and normalizes current velocity, dissolved oxygen, and surface temp into the risk rating pipeline in real time. Big one.
- Added support for multi-cage site aggregation so a single policy can span a whole pen cluster and get a blended risk score instead of pricing each cage individually. (#771)
- Storm surge probability engine now ingests NWS/NOAA ensemble forecast data alongside the sensor feeds — makes the forward-looking risk component actually defensible.
- Docs are still a work in progress.