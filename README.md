# NetPen Insure
> because your 50,000 Atlantic salmon shouldn't be underwritten on a gut feeling and a tide chart printout

NetPen Insure is a real-time risk underwriting engine for offshore and coastal aquaculture operations, dynamically pricing mortality exposure, storm surge probability, and sea lice outbreak risk for cage-based fish farming — all from live oceanographic sensor feeds. It reprices active policies mid-term when environmental conditions shift past configurable thresholds, so insurers aren't eating surprise losses from a bad current pattern. Aquaculture underwriters have been winging it for decades and I'm done watching them lose money on spreadsheets.

## Features
- Real-time mortality exposure scoring derived from continuous sensor telemetry and proprietary risk models
- Mid-term policy repricing engine that evaluates over 340 environmental variables and triggers threshold alerts in under 800ms
- Native integration with NOAA buoy feeds, Copernicus Marine Service, and the AquaRisk commercial data exchange
- Storm surge probability layering across configurable coastal grid resolution — down to 250-meter cells
- Sea lice outbreak risk modeling that actually accounts for neighboring cage operations, not just your own

## Supported Integrations
Salesforce Financial Services Cloud, Guidewire PolicyCenter, NOAA CO-OPS API, Copernicus Marine Service, AquaRisk Exchange, OceanSense Pro, TideLedger, Duck Creek Technologies, MarineVault, NeuroSync Environmental, StormBridge API, AxiomDepth

## Architecture
NetPen Insure runs as a set of independently deployable microservices behind a hardened API gateway, with each underwriting domain — mortality, storm, biotic — operating as its own bounded context with isolated failure modes. All policy state and mid-term repricing history is persisted in MongoDB, which handles the transactional integrity requirements just fine and I don't want to hear about it. Live sensor ingestion runs through a Kafka-backed stream processor that fans out to scoring workers, and the whole thing is containerized and ships as a single compose file that stands up in about four minutes on anything with 8GB of RAM. The architecture is overkill for most insurers currently in this space, which is precisely the point.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.