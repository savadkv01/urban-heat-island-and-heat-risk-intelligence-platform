---
description: "Stage 03: Research, verify and profile candidate heat, climate, land-cover, population, boundary and building sources, with licences, access, quotas and measured sample coverage."
agent: "agent"
---

# Stage 03: Source Discovery and Profiling

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md`, `docs/measurement-spec.md`, `docs/domain-glossary.md`

**Prerequisites:** Stages 01–02 `complete`. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** a verified source register and a profiling report, based on documentation **and** bounded measured probes, for every source an MVP capability needs. Separate catalogue/metadata access from asset download access.

**Non-goals:** final geography (Stage 04), pipeline code (Stage 09), full downloads.

## 2. Domain-learning Objective

Explain, per source family: product level and processing, native vs delivered resolution, temporal sampling and overpass time, QA/cloud flags, scaling factors and units (e.g. Kelvin with scale/offset), licence and attribution, and whether it is an **observation**, a **model/reanalysis** or a **modelled estimate** (e.g. gridded population).

## 3. Candidate Sources (verify; none is approved)

| Family | Candidates to research | Notes to verify |
| --- | --- | --- |
| LST (fine) | Landsat 8/9 Collection 2 Level-2 Surface Temperature (USGS; also on Planetary Computer / Earth Search STAC) | 30 m product grid, coarser native thermal; daytime only for ST; cloud/shadow and emissivity caveats documented by USGS |
| LST (fine, variable time) | ECOSTRESS L2 LSTE (NASA LP DAAC) | 70 m; ISS orbit gives varying times incl. night; Earthdata login |
| LST (coarse, day/night) | MODIS / VIIRS LST | ≈ 1 km; daily day/night; context and validation |
| LST (coarse) | Sentinel-3 SLSTR LST (Copernicus) | ≈ 1 km |
| Optical context | Sentinel-2 L2A (NDVI, albedo proxies, built-up) | 10–20 m; no thermal band |
| Reanalysis | ERA5, ERA5-Land (Copernicus CDS) | ≈ 9 km hourly (ERA5-Land); CDS account and licence |
| Point/area climate | NASA POWER API | ≈ 0.5° meteorology; rate-limit guidance |
| Stations | Open station archives (e.g. NOAA ISD/GHCN, national met services) | Reference evidence for air temperature |
| Land cover | ESA WorldCover, Dynamic World, GHSL built-up | Modelled products, not change observations |
| Population | WorldPop (100 m, age/sex), GHSL-POP, official census | Modelled vs register-based; licence |
| Boundaries | Official statistical/planning districts, OSM admin/place polygons, geoBoundaries | Neighbourhood-scale availability is a key feasibility question |
| Buildings | OSM, Overture Maps, other open footprint datasets | Coverage, roof area/height attributes, licence (ODbL/CDLA) |
| Street trees/green | OSM, canopy height products | Coverage and licence |
| Access route | Google Earth Engine (optional) | Non-commercial eligibility, quotas, export limits; never a hard dependency |

## 4. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Which candidates enter profiling** (explain role and licence of each).
2. **Probe budget and location:** maximum bytes downloaded (e.g. ≤ 1 GB), scratch folder (git-ignored), time box.
3. **Test geography for profiling:** a small box in the preferred UAE city plus, if useful, a fallback-city box, to compare data availability before Stage 04.
4. **Accounts:** which free accounts the user is willing to create (Earthdata, CDS, CDSE). Credentials go into an untracked `.env` or credential store, never chat.

## 5. Evidence and Probe Plan

After approval only:
1. Isolated, git-ignored virtual environment; ask before installing packages.
2. For each source: catalogue search over the test box and the candidate season; read QA and value metadata; retrieve the **minimum** sample (windowed reads where possible); compute value ranges, valid fraction, scene counts per summer month, day/night counts, file sizes and request timings.
3. For boundaries and demographics: record the finest spatial unit with open data, variables available, year, licence and access method. If not publicly available, record **not available** with the evidence.
4. Record commands, environment and byte counts. Never claim a download that did not happen.

## 6. Approval Gate

Approve the probe plan before running it, and approve the MVP source selection after reviewing the results.

## 7. Work Steps

1. Write `docs/source-register.md`: one row per source with provider, collection ID, product level/version, licence and attribution, access/auth, quotas, formats/assets, temporal availability, spatial coverage, known issues, verification date/URLs and status (verified/candidate/rejected).
2. Write `docs/profiling-report.md` with measured results and anomalies.
3. Add a capability-coverage table showing which capability each source supports and the remaining gaps (especially vulnerability and intervention inputs).
4. Keep the probe script under `tools/probes/` only if the user approves keeping it.
5. Record ADRs for upstream providers/access model and the MVP source set.

## 8. Deliverables

- `docs/source-register.md`, `docs/profiling-report.md`
- Optional probe script; ADRs; project-state updates

## 9. Acceptance Checks

- Every MVP capability has at least one verified source or an explicit gap.
- Every licence is cited with an access date.
- Probe byte usage is within the approved budget.
- Neighbourhood-scale boundary and demographic availability is explicitly answered for the preferred geography.

**What falsifies success:** a source marked verified without a measured read, or a vulnerability capability kept in MVP with no data source.

## 10. Failure and Blocker Handling

If key UAE data is unavailable, present options for Stage 04: fallback geography, exposure-only vulnerability, or a coarser spatial unit. The user decides.

## 11. State, Completion Report and Handoff

- Update project state and traceability; list risks for Stage 04.
- Suggested commit subject (propose only): `docs: add verified source register and profiling report`
- Next prompt: `04-geography-and-feasibility-pilot.prompt.md`. Do not run it automatically.
