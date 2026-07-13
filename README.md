# NetPen Insure — Underwriting Engine

[![Build](https://img.shields.io/badge/build-passing-brightgreen)](https://ci.netpen.internal/netpen-uw)
[![Mid-Term Repricing](https://img.shields.io/badge/mid--term%20repricing-LIVE%20v1.4-blue)](./docs/repricing.md)
[![Oceanographic Feeds](https://img.shields.io/badge/ocean%20feeds-14%20live-0077b6)](./docs/feeds.md)
[![Version](https://img.shields.io/badge/version-2.7.1-lightgrey)](./CHANGELOG.md)

> Aquaculture risk underwriting platform for net pen and cage-based salmon/trout operations. Handles policy lifecycle, storm surge exposure scoring, and mortality event correlation.

---

## Overview

NetPen Insure is the core underwriting engine behind our marine aquaculture insurance products. It ingests real-time oceanographic data, runs exposure models against insured cage clusters, and flags anomalies for manual review or automatic repricing triggers.

We started this in like 2021 and it's grown into something I'm not entirely sure I understand anymore. Proceed accordingly.

---

## What's New in v2.7.1

### Cage-Cluster Mortality Correlation (NEW)

Finally shipped this after it sat in the `feature/cluster-mortality` branch for ~6 weeks. Blocked on data from Reidar's team until they exported the 2023–2025 retrospective mortality CSVs properly (see #NP-441).

The `ClusterMortalityCorrelator` class in `src/risk/cluster_mortality.py` now:

- Groups insured cages by spatial cluster (configurable radius, default 800m)
- Applies a contagion multiplier when mortality events in adjacent cages exceed the threshold defined in `config/mortality_thresholds.yaml`
- Feeds correlation scores into the premium adjustment pipeline
- Emits `CLUSTER_ALERT` events to the webhook queue when the score exceeds 0.74 (don't ask why 0.74, it came from the actuarial team and I'm not going to argue)

To enable:

```yaml
# config/features.yaml
cluster_mortality_correlation:
  enabled: true
  radius_meters: 800
  contagion_multiplier_cap: 2.3
```

Disabled by default on existing policies until we backfill the spatial index. Talk to Dmitri if you're touching the backfill script — it has some edge cases around sites with overlapping lease boundaries that will absolutely ruin your evening.

### Mid-Term Repricing

Badge above is now live. The repricing engine (`src/pricing/midterm.py`) triggers when:

1. A storm surge event is recorded within 15nm of an insured site
2. Cumulative mortality in the current policy period exceeds 8% by biomass
3. An oceanographic feed anomaly score crosses the configured threshold

Repricing is non-binding by default (insurer review required). You can flip `auto_apply: true` in `config/repricing.yaml` but I'd talk to someone first. Probably Elena. She knows where the bodies are buried re: regulatory requirements in NO and BC jurisdictions.

<!-- TODO: NP-512 — add repricing audit log export before the Q3 regulator review, Silje asked for this on June 2nd and I keep forgetting -->

---

## Oceanographic Feeds — 14 Live Integrations

Up from 11. We added three new feeds in this sprint. Full list:

| # | Feed | Provider | Refresh | Notes |
|---|------|----------|---------|-------|
| 1 | Norwegian Sea Surface Temp | MET Norway | 6h | stable, been running since v1.0 |
| 2 | North Atlantic Wave Height | ECMWF | 3h | |
| 3 | Scottish Coastal Salinity | CEFAS | 12h | sometimes flaky on weekends |
| 4 | Chilean Fjord Current | SHOA | 6h | latency issues in Q1, seems ok now |
| 5 | Faroe Shelf Thermocline | Havstovan | 6h | |
| 6 | BC Tidal Flow Index | DFO Canada | 1h | |
| 7 | Tasmanian Sea State | BOM Australia | 3h | added v2.5 |
| 8 | Irish Sea Turbidity | Marine Institute IE | 12h | |
| 9 | NS Atlantic Surge Model | NOAA NDBC | 1h | added v2.5 |
| 10 | NZ Marlborough Sounds Temp | NIWA | 6h | added v2.6 |
| 11 | Mediterranean Rearing Zones | CMEMS | 6h | added v2.6 |
| 12 | Icelandic Current Anomaly | **IMO** | 3h | **NEW v2.7.1** |
| 13 | Patagonian Wind-Driven Upwelling | IFOP Chile | 6h | **NEW v2.7.1** — took forever to get API access |
| 14 | Shetland Storm Surge Index | SAMS UK | 1h | **NEW v2.7.1** — replaces the old manual scrape Mikael had set up |

Feed adapters live in `src/feeds/`. Each one extends `BaseOceanographicFeed`. If a feed goes silent for >2 refresh cycles it gets flagged and the affected site scores are frozen at last-known until it recovers. This logic is in `src/feeds/watchdog.py` and I'm not happy with it but it works.

Shetland feed (#14) specifically — ja, det er litt komplisert. The SAMS endpoint returns data in an oddly nested structure that doesn't match their published schema. The adapter has a workaround. Don't touch `_parse_sams_response()` unless you really know what you're doing. There's a comment in there.

---

## Setup

```bash
pip install -r requirements.txt
cp config/local.example.yaml config/local.yaml
# fill in your DB connection and feed API keys
python -m netpen.uw migrate
python -m netpen.uw serve
```

You'll need credentials for at least the MET Norway and ECMWF feeds to get anything useful out of local dev. Ask in #platform-infra or check 1Password (vault: `netpen-dev`).

---

## Running Tests

```bash
pytest tests/ -v
# integration tests need the feed mocks running:
pytest tests/integration/ --mock-feeds
```

The cluster mortality tests are in `tests/risk/test_cluster_mortality.py` and they're slow because of the spatial indexing. Run them with `-m cluster` to target just those. There are currently 2 skipped tests marked `@pytest.mark.skip("need 2024 biomass data from Reidar")` — that's on me, I'll sort it out.

---

## Architecture

```
src/
  feeds/          # oceanographic feed adapters + watchdog
  risk/           # exposure scoring, cluster_mortality, storm surge
  pricing/        # base rating, midterm repricing, endorsements
  policy/         # lifecycle management
  api/            # FastAPI routes
config/
  feeds.yaml
  features.yaml
  repricing.yaml
  mortality_thresholds.yaml
```

Nothing fancy. It's a FastAPI app backed by Postgres with a Redis queue for the webhook stuff. The exposure model is CPU-heavy so we run it in separate workers — see `docker-compose.workers.yml`.

---

## Known Issues / Tech Debt

- The Patagonian upwelling feed (#13) has a timezone offset bug that only manifests during southern hemisphere DST. Logged as NP-529. Haven't fixed it yet because DST ended and I can't reproduce it until October.
- Mid-term repricing doesn't currently handle co-insurance splits correctly. NP-501. Elena is aware.
- `ClusterMortalityCorrelator` holds the spatial index in memory. Fine for now, will be a problem if we get to >2000 insured sites. Revisit before then.
- 하... the CMEMS adapter is held together with wishes. If it breaks check the token refresh logic first.

---

## Deployment

Internal only. See `docs/deployment.md`. Don't deploy on Fridays. I'm serious.

---

## Contact

If something is on fire: Slack `#netpen-uw-alerts` or ping me directly.
If it's about the actuarial models: that's the actuarial team's problem, not mine.