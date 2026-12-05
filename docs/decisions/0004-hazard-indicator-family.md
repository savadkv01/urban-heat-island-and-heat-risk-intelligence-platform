# 0004. Hazard indicator family

- Status: accepted
- Date: 2026-12-05
- Stage: 02-domain-and-measurement
- Affected stages: 03, 04, 09, 10, 12, 13, 17, 18, 19

## Question

Which family of surface-heat indicators is the primary hazard input? This sets the required sensors (day only, or day and night), the ingestion volume and what the hotspot products can claim.

## Options considered

1. **Daytime intra-urban LST anomaly only (Landsat C2 L2 ST).** Leanest and most routine (8-day combined revisit). Misses night heat, which is when arid-city heat islands peak. Lowest laptop cost.
2. **Daytime intra-urban anomaly as primary, plus ECOSTRESS night LST as a supplementary layer, kept only if Stage 03 shows enough clear night scenes.** Captures the night signal at 70 m. Irregular ISS sampling. Moderate extra ingestion and storage.
3. **Option 2 plus ERA5-Land (≈9 km) air-temperature / heat-stress context**, labelled context-only. Adds a third source family and coarse-scale caveats.
4. Custom.

## User selection

Option 2: **daytime intra-urban LST anomaly (primary) plus a conditional ECOSTRESS night-time supplementary layer.**

## Rationale

The evidence shows that arid cities, Abu Dhabi included, have an inverted or weak daytime SUHI against the desert and their strongest heat island at night. A daytime-only product would understate the heat-island signal. Making night conditional on measured coverage keeps the MVP deliverable if ECOSTRESS night data is too sparse.

## Evidence

- Verified: Landsat 8/9 descending equator crossing ≈10:00 local time; 16-day repeat each, 8-day combined (ESA Earth Online, Landsat-9 overview, accessed 2026-12-05).
- Verified: Landsat C2 L2 ST derivation, scale and offset, `ST_QA` (USGS, accessed 2026-12-05).
- Verified: ECOSTRESS ECO_L2T_LSTE v002 at 70 m (NASA Earthdata, accessed 2026-12-05). ISS precessing orbit samples different times of day (Li et al. 2021, RSE; secondary note; accessed 2026-12-05).
- Verified: Abu Dhabi daytime SUHI inversion of 5–6 K in summer and a night SUHI of 2–3 K (Lazzarini et al. 2013, RSE 130; accessed 2026-12-05).
- Verified: arid-zone SUHI weakest at 10:30 and strongest at 22:30 LT (Chakraborty & Lee 2019, IJAEOG; accessed 2026-12-05).
- Assumption: ECOSTRESS summer night coverage over the AOI is sufficient. Stage 03 measures it.

## Consequences

- The hazard is defined relative to the **urban** distribution (intra-urban anomaly). Urban-vs-desert SUHI is context only. See [measurement-spec.md](../measurement-spec.md) C8, H1 and H2.
- Stage 03 must measure ECOSTRESS night-scene counts, hours and QC. If they are insufficient, H2 is reported as unavailable and H1 carries the MVP.
- Day and night are never pooled. They are compared by rank or pattern only.
- Reanalysis heat-stress context (option 3) is not in the MVP. It can be added later through a new decision.
- Ingestion (Stage 09) covers two thermal product families if H2 is kept.
