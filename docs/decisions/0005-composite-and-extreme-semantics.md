# 0005. Composite and "extreme" semantics

- Status: accepted
- Date: 2026-12-05
- Stage: 02-domain-and-measurement
- Affected stages: 04, 10, 12, 13, 17

## Question

Within the annual summer cadence (ADR 0002), how is the seasonal LST composite built, and what does "hot" or "extreme" mean? This sets robustness to cloud and dust contamination and what the hotspot products represent.

## Options considered

1. **Per-pixel summer median of valid LST; hotspots defined relatively** (intra-urban z-score or percentile plus Gi\* with FDR). No absolute "extreme" threshold. Robust to residual contamination. Describes a typical summer overpass rather than the worst day.
2. **Per-pixel high-percentile (e.g. P90) composite** for hot-day surface conditions. Closer to "extreme", but amplifies residual cloud or dust and is unstable with few scenes.
3. **Composite only scenes acquired on reanalysis hot days** (ERA5-Land Tmax above a summer percentile). Links to air-temperature extremes, but leaves fewer scenes and adds a reanalysis dependency.
4. Custom.

## User selection

Option 1: **per-pixel summer median; relative hotspot definition; no absolute extreme threshold.**

## Rationale

Planning decisions need persistent patterns, not single dates. The median resists the contamination expected from summer dust, haze and residual cloud. A relative definition avoids presenting an unvalidated absolute LST threshold as "dangerous".

## Evidence

- Verified: unmodelled dust aerosol can bias thermal-infrared LST by up to about −3 K at nadir (simulation; IEEE 10640445, accessed 2026-12-05). Operational LST products are affected by heavy dust (IEEE 10089550, accessed 2026-12-05).
- Verified: Benjamini–Hochberg FDR procedure (JRSS-B 57(1), 1995; accessed 2026-12-05). Getis-Ord Gi\* and LISA (Anselin 1995; accessed 2026-12-05).
- Assumption: scene counts per summer are enough for a stable median. Stage 03 measures this.

## Consequences

- Products store `n_valid`, IQR and median `ST_QA` alongside the median ([measurement-spec.md](../measurement-spec.md) C6, §4).
- "Extreme" in this MVP means **relatively hot within the city**, not an absolute danger level. Labels and the report must say so.
- The exact months and the minimum `n_valid` are proposed targets for Stages 04 and 12.
- Hot-day or event semantics (options 2–3) remain available for the deferred heat-wave increment.
