---
description: "Stage 11: Implement Spark/Sedona vector cleaning, H3/spatial-unit indexing, zonal-statistics tables, population allocation, building/green-space features and incremental lakehouse tables, with a benchmark."
agent: "agent"
---

# Stage 11: Spatial Indexing and Lakehouse

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/architecture.md`, `docs/data-model.md`, `docs/governance-security.md`, Stage 09–10 outputs

**Prerequisites:** Stages 01–10 `complete`. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** clean vector layers, spatial-unit and H3 indexes, per-unit zonal statistics and feature tables, maintained incrementally in the approved table format.

**Non-goals:** hotspot classification, vulnerability scoring and ML (Stages 12–14).

## 2. Domain-learning Objective

Explain: H3 hierarchical hexagons and resolution choice; spatial partitioning and why naive spatial joins explode; area-weighted vs centroid allocation of population; zonal statistics edge effects and partial pixels; ODbL implications when OSM features are joined into tables.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **H3 resolution(s)** and their relationship to the approved spatial unit.
2. **Zonal statistics engine:** Python (e.g. exactextract/rasterstats) producing rows that Spark ingests vs Sedona raster functions if verified.
3. **Feature set** for downstream use: e.g. building coverage, roof area, impervious share, NDVI/tree proxy, distance to water/parks, population density, road density.
4. **Incremental rule:** MERGE keys and partitioning.

## 4. Evidence Plan

Benchmark one meaningful operation (e.g. building–unit spatial join with aggregation) in Spark/Sedona vs a simpler geopandas baseline on the same data; report runtime and memory honestly.

## 5. Approval Gate

Approve the plan before implementation.

## 6. Work Steps

1. Vector cleaning (validity, CRS, deduplication) for boundaries, buildings, OSM green/water/roads.
2. Spatial-unit ↔ H3 mapping table; zonal statistics of silver rasters per unit and H3 cell, including coverage fractions.
3. Population allocation per unit (and age groups if available).
4. Feature tables with schema checks and MERGE upserts; small-file compaction.
5. Tests: invalid geometry, CRS mismatch, empty unit, idempotent MERGE. Run immediately after the first job.
6. Benchmark report.

## 7. Deliverables

- Spark/Sedona jobs, Python zonal modules, tables, tests, `docs/benchmarks/spatial-join.md`, ADRs, project-state update.

## 8. Acceptance Checks

- Population totals per AOI reconcile with the source within a stated tolerance.
- Every per-unit statistic carries a coverage fraction.
- MERGE reruns are idempotent.
- Benchmark recorded with environment.

**What falsifies success:** claiming Spark local speed-ups as distributed scalability; unit statistics without coverage.

## 9. Failure and Blocker Handling

If Sedona/Spark versions conflict, present options (pin change, Python fallback for that job) and let the user decide.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(spatial): add H3 indexing, zonal statistics and feature tables`
- Next prompt: `12-heat-hazard-and-hotspot-products.prompt.md`. Do not run it automatically.
