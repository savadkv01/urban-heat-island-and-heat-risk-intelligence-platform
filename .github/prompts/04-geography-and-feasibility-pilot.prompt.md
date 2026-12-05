---
description: "Stage 04: Capture laptop and budget constraints, choose the geography (UAE or evidence-based fallback), spatial units and period, and run an approved feasibility pilot with go/no-go gates."
agent: "agent"
---

# Stage 04: Geography, Spatial Units and Feasibility Pilot

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md`, `docs/measurement-spec.md`, `docs/source-register.md`, `docs/profiling-report.md`

**Prerequisites:** Stages 01–03 `complete`. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** fix the geography, neighbourhood spatial unit and analysis period on evidence; prove the laptop can process them; prove that interpretable heat variation **and** usable exposure/vulnerability inputs exist. Do this before investing in infrastructure.

**Non-goals:** Docker Compose, Airflow and Spark setup (Stage 08); production code (pilot scripts are disposable unless approved).

## 2. Domain-learning Objective

Explain:
- How AOI size, pixel size, number of scenes and seasons drive data volume.
- Why the spatial unit (official districts, OSM neighbourhoods, H3 hexagons, regular grid) changes results (MAUP) and how it affects Power BI aggregation and stakeholder interpretability.
- Why a pilot needs **reference/control areas** (e.g. large parks, water, desert reference, dense old core) alongside expected hotspots (industrial areas, large car parks, dense low-vegetation districts).
- How cloud, dust and QA masking reduce effective observations, and why summer may be clear yet hazy in Gulf cities.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Laptop and environment constraints:** CPU, RAM, free disk, OS and WSL2 status, Docker memory allocation, bandwidth/data cap, hours per week. Never request secrets.
2. **Data and runtime budget:** max total download, max disk footprint, max single-job runtime.
3. **Geography:** 2–4 evidence-backed options, for example
   - (a) A bounded UAE city area where Stage 03 found usable boundaries and population inputs.
   - (b) A UAE area with exposure-only vulnerability (population grid; no demographics), clearly downgraded.
   - (c) A fallback city with rich open neighbourhood statistics and station data.
   - (d) Custom polygon.
   Show area, data availability per capability and the expected story for an authority.
4. **Spatial unit and period:** e.g. official districts vs H3 resolution 8/9 vs 100 m grid; summers (e.g. Jun–Sep) over N years, plus optional heat-wave events. Show the volume estimate for each.

## 4. Evidence and Probe Plan (Pilot)

Run only after approval of plan, budget and scratch location.

1. Isolated, git-ignored environment; ask before installing.
2. For the selected geography and period: STAC/API searches; minimal windowed retrieval; compute a QA-masked summer LST composite and a simple LST anomaly; aggregate to the chosen spatial unit; join a population/exposure layer.
3. Measure and record: bytes transferred, disk growth, wall time, peak memory, valid-observation count per pixel and per unit, and the share of units with sufficient coverage.
4. Inspect controls and expected hotspots. Compare the LST pattern with an independent reference if available (e.g. a station's air temperature trend or a coarse MODIS LST), labelled appropriately; same-source visual review is not ground truth.

## 5. Go/No-go Gates (approved before results)

Propose gates as **proposed targets**, for example:
- ≥ X % of spatial units have ≥ N valid LST observations per season.
- Pilot runtime and peak memory within budget; full-scope extrapolation within disk/download budget.
- Controls behave plausibly (e.g. large irrigated parks cooler than adjacent dense blocks) with stated tolerance.
- Exposure inputs exist for ≥ Y % of units; demographic vulnerability inputs exist or the capability is explicitly downgraded.

## 6. Approval Gates

1. Approve constraints and budget.
2. Approve pilot plan and gates.
3. Approve final geography, spatial unit, period and scope via ADRs. Record `no-go` or `go with waiver` honestly.

## 7. Work Steps

1. Store the AOI as `config/aoi/<name>.geojson` (EPSG:4326) and the spatial-unit definition as versioned config; record the processing CRS (a local projected CRS such as the relevant UTM zone).
2. Write `docs/feasibility-pilot.md`: constraints, candidates, chosen scope, method, measurements, gates and outcomes, scaling estimates with formulae, risks and handoffs.
3. Record ADRs for constraints/budgets, geography, spatial unit and period, and pilot outcome.
4. Update requirements traceability.

## 8. Deliverables

- `docs/feasibility-pilot.md`, AOI and spatial-unit config, ADRs, project-state update.

## 9. Acceptance Checks

- Every gate has a measured value or an explicit `not measured` with reason.
- AOI geometry validated (valid, closed, expected CRS) with a geometry library.
- Scaling estimates show formulae and measured inputs.

**What falsifies success:** a go decision with an unmeasured gate; estimates presented as measurements; a vulnerability capability retained without inputs.

## 10. Failure and Blocker Handling

If gates fail, present options: shrink AOI, change unit or period, downgrade or drop a capability, switch geography, or revisit Stage 01. The user decides.

## 11. State, Completion Report and Handoff

- Update project state with measured budgets, chosen scope and outcome; list risks for Stage 05.
- Suggested commit subject (propose only): `docs: record geography, spatial units and feasibility pilot results`
- Next prompt: `05-solution-and-data-architecture.prompt.md`. Do not run it automatically.
