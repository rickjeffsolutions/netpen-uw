# CHANGELOG — netpen-uw (NetPen Insure Underwriting Pipeline)

All notable changes to this project will be documented in this file.
Format loosely follows Keep a Changelog. Loosely. Don't @ me.

---

## [Unreleased]

- still trying to figure out why the batch reconciler eats memory on Fridays specifically
- Kofi's refactor of the zone-rating module (blocked on data team, as always)

---

## [2.7.4] — 2026-06-19

### Mid-term repricing pipeline — maintenance patch

Finally getting around to documenting this. It's been sitting in prod since Tuesday.
Shoutout to Renata for catching the sensor feed bug before the 4am rerun, I owe her a coffee.

<!-- NP-1183 / tracker ref: UW-REPRICE-441 -->

#### Fixed

- **Sensor feed desync on multi-pen deployments**: upstream feed was arriving with ~340ms jitter that
  pushed it past our ingestion window. Increased tolerance buffer from 200ms → 600ms. Hacky but works.
  Will revisit properly in 2.8 when we redo the ingest layer. Probably.

- **Mid-term repricing skipping pens with null `bio_density` field**: was treating null as zero and
  short-circuiting the recalculation entirely. Now falls back to regional average from the lookup table.
  This was silently wrong for like six weeks, fun discovery at 11pm on a Thursday. Gracias, Mateus.

- **Off-by-one in repricing window boundary check**: `repricing_eligible_days` was using `<` instead of
  `<=` so pens at exactly day 90 were excluded. Classic. Fixed. Moving on.

- **Feed parser rejecting ISO 8601 timestamps with offset**: some sensor vendors send `+00:00` instead of
  `Z`. Parser was choking on it. Added normalization step. 正常了。

#### Changed

- **Threshold adjustments — biomass weight tier 3**: upper limit raised from 4.2kg → 4.6kg per
  request in NP-1177 (Sigrid from actuarial said the old value was calibrated against 2022 data,
  which apparently was a weird year for Atlantic salmon. ok). Lower limit unchanged.

- **Repricing pipeline now logs sensor feed source per run**: was too hard to debug which feed was
  being used when something went wrong. Now it's in the run manifest. Should have done this in 2.5.

- **`uw_score` recalculation now excludes pens in "suspended" status**: previously these were
  included but marked as excluded *after* the fact, which inflated processing time for no reason.
  Exclusion is now pre-filter. ~12% faster on the test cluster, YMMV in prod.

#### Known Issues / Notes

- The sensor feed improvement does NOT fix the duplicate-event problem on the Faroe node.
  That's a separate thing. See NP-1191. Do not mix these up. I'm serious.
  // TODO: ask Dmitri if this is a firmware issue or something we can handle on our end

- Threshold change in tier 3 has NOT been backported to the batch repricing path, only the
  mid-term pipeline. This was intentional for now but I'm already forgetting why. Left a note
  in `uw/batch/reprice.py` line 312 approximately. Approximately.

- There's a race condition somewhere in `feed_aggregator.go` that shows up maybe 1 in 800 runs.
  Haven't been able to reproduce it reliably. // пока не трогай это

---

## [2.7.3] — 2026-05-28

### Hotfix

- Fixed nil pointer panic in `sensor/feed_normalizer.go` when upstream sends empty payload on
  heartbeat ticks. Caused silent drop of entire run. Bad. Very bad.
- Bump `go-retryablehttp` to 0.7.7 (CVE thing, low severity, still)

---

## [2.7.2] — 2026-05-14

#### Changed

- Adjusted `lice_pressure_index` weighting in tier-1 scoring: 0.18 → 0.22. Actuarial signed off.
  See CR-2291.
- Minor logging improvements in the repricing scheduler (finally readable stack traces)

#### Fixed

- Repricing scheduler was using local timezone instead of UTC for window calculations. Only
  affected deployments in GMT+1 or higher. So, Norway. Which is all of them. Great.

---

## [2.7.1] — 2026-04-30

- dependency updates, nothing interesting
- fixed a yaml parsing issue in the config loader that only showed up on arm64. don't ask

---

## [2.7.0] — 2026-04-11

### Mid-term repricing pipeline — initial release

First working version of the automated mid-term repricing flow. Connects to sensor feeds,
evaluates biomass delta against underwriting thresholds, triggers repricing requests via
the policy engine API.

Not finished. Shipping anyway. Deadline was April 9th so.

Known gaps at time of release documented in internal doc UW-REPRICE-DESIGN-v3 (Confluence, sorry).

---

## [2.6.x]

See `CHANGELOG_legacy.md`. I split the file because it was getting unwieldy and git diff was
becoming a nightmare. The old entries go back to 2024-08. Nothing in there you need.