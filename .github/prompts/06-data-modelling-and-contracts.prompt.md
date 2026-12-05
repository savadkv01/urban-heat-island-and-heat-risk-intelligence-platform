---
description: "Stage 06: Define grains, keys, spatial/temporal semantics, contracts and the Power BI star schema for scenes, grids, spatial units, heat, exposure, vulnerability, risk, interventions, quality and lineage."
agent: "agent"
---

# Stage 06: Data Modelling and Contracts

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md`, `docs/measurement-spec.md`, `docs/source-register.md`, `docs/feasibility-pilot.md`, `docs/architecture.md`

**Prerequisites:** Stages 01–05 `complete`. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** documented, versioned data contracts for every layer and product, and a BI-ready dimensional model.

**Non-goals:** implementing pipelines (Stages 09–15) or the Power BI report (Stage 19).

## 2. Domain-learning Objective

Explain: observation time vs ingestion time vs processing time; local solar overpass time vs UTC; nodata denominators (coverage = valid / eligible pixels); why rasters stay rasters and tables hold zonal summaries rather than one row per pixel; how H3 cell IDs and spatial-unit IDs act as join keys; slowly changing spatial units (boundary versions); and why BI star schemas need conformed dimensions.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Spatial keys:** official unit ID vs H3 cell (which resolution) vs both with a mapping table; handling of units that span AOI edges.
2. **Temporal grain:** per scene, per month, per season, per heat-wave event; how a "season" and "event" are keyed.
3. **Map-ready export format** for vectors: GeoParquet + FlatGeobuf/GeoJSON/PMTiles; and the Power BI geometry approach (WKT, centroids, TopoJSON for Shape map, or H3 boundaries) — subject to Stage 05 verification.
4. **Contract tooling:** e.g. ODCS-style YAML contracts tested with a CLI, pandera schemas in code, or both.

## 4. Evidence Plan

Check the chosen formats against current documentation (GeoParquet version, Power BI support for chosen geometry representation). No downloads.

## 5. Approval Gate

Present the entity list, grains, keys and contract approach; write after approval.

## 6. Work Steps

1. Write `docs/data-model.md` covering at least:
   - Source items/assets and acquisition manifests.
   - AOI and spatial-unit versions; H3 mapping.
   - Analysis grid definition (CRS, resolution, origin).
   - Processing runs and lineage records.
   - Heat products: scene LST stats, seasonal composites, anomalies, hotspot classes (rasters + per-unit summaries).
   - Exposure and vulnerability: input indicators, normalised values, weights version, composite score, sensitivity ranges.
   - Risk model features, predictions, model version, validation metrics.
   - Intervention screening: candidate areas, feasibility flags, priority scores, assumptions version.
   - Quality results and resource usage.
2. Define a **Power BI star schema**: facts (e.g. `fact_unit_heat_season`, `fact_unit_risk`, `fact_intervention_candidate`) and dimensions (`dim_spatial_unit`, `dim_season`, `dim_indicator`, `dim_model_version`, `dim_source`), with measures listed (definitions only, DAX in Stage 19).
3. Deterministic IDs, partitioning, schema evolution and incremental update rules; source-to-target mappings.
4. Write contracts under `contracts/` (or the approved location).
5. Record ADRs.

## 7. Deliverables

- `docs/data-model.md`, contracts, ADRs, project-state update.

## 8. Acceptance Checks

- Every gold product has a contract with grain, key, units, nodata semantics and coverage fields.
- Every Power BI fact joins to conformed dimensions.
- No table stores one row per pixel by default.

**What falsifies success:** a vulnerability score without a weights version; a heat summary without coverage denominator.

## 9. Failure and Blocker Handling

If a key cannot be stable (e.g. boundaries change), record the versioning strategy as an open risk and ask the user.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `docs: add data model, contracts and BI star schema`
- Next prompt: `07-governance-ethics-and-security-design.prompt.md`. Do not run it automatically.
