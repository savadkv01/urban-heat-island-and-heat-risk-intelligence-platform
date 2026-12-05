---
description: "Stage 18: Publish gold raster products through a local STAC API with dynamic tiles and a lightweight map view, plus BI-ready serving tables/views, with attribution and secure defaults."
agent: "agent"
---

# Stage 18: STAC API and Map Serving

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/architecture.md`, `docs/data-model.md`, `docs/governance-security.md`, `docs/quality-gates.md`, Stage 12–17 outputs

**Prerequisites:** Stages 01–17 `complete` or explicitly waived. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** searchable STAC metadata for published raster products, dynamic tiles, a minimal map view for raster layers, and stable serving tables/views (e.g. PostGIS) that Stage 19's Power BI report consumes.

**Non-goals:** the Power BI report itself (Stage 19); public internet exposure unless approved in Stage 07.

## 2. Domain-learning Objective

Explain STAC Collections/Items/assets and extensions (projection, raster, processing); metadata APIs vs tile servers; colour ramps and legends for LST (diverging vs sequential, units); why Power BI consumes aggregated tables while the map view shows rasters.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Collections and Item granularity:** e.g. one Collection per product, one Item per season/event.
2. **Map view scope:** layers (LST anomaly, hotspots, vulnerability classes, intervention priorities), legend and uncertainty display, link-out from Power BI.
3. **Serving tables/views for BI:** PostGIS views vs Parquet exports (per Stage 05), refresh mechanism, read-only role.
4. **Attribution display:** where and how source notices appear.

## 4. Evidence Plan

Test actual asset retrieval and tile rendering for one Item; test view latency on the laptop.

## 5. Approval Gate

Approve the serving plan before implementation.

## 6. Work Steps

1. Publish STAC Items after quality gates; deterministic IDs; correct extents; processing/lineage fields; attribution.
2. Configure the tiler (pgSTAC-backed where approved) and a minimal MapLibre view with legends, units, coverage and uncertainty.
3. Create BI serving views/exports with a read-only role and documented columns; enforce Stage 07 sensitivity rules.
4. Tests: STAC validation, asset reachability, tile non-blank, view contract tests. Run immediately.
5. `docs/runbooks/serving.md`.

## 7. Deliverables

- STAC publication code, serving config, map view, BI serving views/exports, tests, runbook, ADRs, project-state update.

## 8. Acceptance Checks

- STAC Items validate; assets fetchable; tiles render non-blank.
- BI views match contracts and exclude restricted fields.
- Services bound per Stage 07.

**What falsifies success:** unindexed or quarantined products reachable as published; a map without units or legend.

## 9. Failure and Blocker Handling

If a component is incompatible, propose an alternative (e.g. static COG + client-side rendering) and let the user decide.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(serving): add STAC publication, tiles, map view and BI serving views`
- Next prompt: `19-power-bi-analytics-and-reporting.prompt.md`. Do not run it automatically.
