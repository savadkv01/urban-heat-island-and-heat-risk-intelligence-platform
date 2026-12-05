---
description: "Stage 05: Design the medallion flow, raster/vector/ML compute responsibilities, storage, orchestration, STAC, map serving and Power BI integration, with ADRs and Mermaid diagrams."
agent: "agent"
---

# Stage 05: Solution and Data Architecture

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md`, `docs/measurement-spec.md`, `docs/source-register.md`, `docs/feasibility-pilot.md`

**Prerequisites:** Stages 01–04 `complete` (Stage 04 outcome go or go-with-waiver). Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** an approved architecture with clear component responsibilities and limits, layer semantics, interfaces, error paths, publication consistency, resource envelopes and deployment profiles.

**Non-goals:** detailed schemas (Stage 06), security controls (Stage 07), installing anything (Stage 08). No claim of distributed-scale performance from Spark local mode.

## 2. Domain-learning Objective

Explain why raster pixels (dense arrays, windowed GDAL I/O) and vector/tabular features (joins, aggregations, spatial indexes) need different compute; why COGs and STAC suit raster publication; why Power BI suits aggregated tabular/vector analytics but not large rasters; and how H3 or grid indexing bridges raster zonal statistics and BI.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait. Present options with laptop-RAM impact.

1. **Storage and table format:** e.g. local filesystem medallion (bronze/silver/gold) with COG rasters + Delta or Iceberg tables + GeoParquet exports; PostGIS as serving store for BI; optional S3-compatible object store. Explain trade-offs.
2. **Raster vs Spark responsibilities:** e.g. Python/rasterio/xarray for pixels and zonal statistics; Spark + Sedona for vector joins, H3 aggregation and incremental tables; or Sedona raster functions where verified.
3. **ML runtime and tracking:** scikit-learn/LightGBM in the Python package; experiment tracking via MLflow (extra service) vs file-based run records. Explain the cost of each.
4. **Serving and BI integration:**
   - Local STAC API (e.g. stac-fastapi-pgstac) + dynamic tiler (e.g. TiTiler) + lightweight MapLibre view for rasters.
   - Power BI Desktop connecting to: (a) PostgreSQL/PostGIS views over gold tables (recommended to evaluate), (b) Parquet/CSV exports on a shared folder, or (c) both. Discuss Power BI's limited native spatial support and candidate map visuals (built-in maps, Azure Maps visual, Shape map, ArcGIS for Power BI) — verify current availability, account requirements and whether data leaves the machine before recommending.
   - Whether Power BI shows rasters at all (e.g. pre-rendered images, or a link out to the MapLibre view).
5. **Orchestration:** Airflow executor and version; pools and concurrency limits within the laptop envelope.

## 4. Evidence Plan

Web-verify current versions, licences and compatibility (Airflow, Spark, Sedona, Delta/Iceberg, PostGIS, pgSTAC, stac-fastapi, TiTiler, MLflow, Power BI connectors and map visuals). Record access dates. No installs or probes unless the user approves a bounded one.

## 5. Approval Gate

Present the architecture summary, ADR list and diagrams for approval before writing final documents.

## 6. Work Steps

1. Write `docs/architecture.md`: context and quality attributes; layer semantics (bronze, silver, gold, published, ops/quality/lineage); component responsibility and limits; interfaces and error paths; publication consistency (ordered staging → validate → promote → index); quality gate layers; lineage approach; data products and catalog; BI integration pattern; resource envelopes and deployment profiles (core, serving, ml, monitoring); requirements traceability; implementation risks and handoffs.
2. Mermaid diagrams: context, components, data flow, local deployment (including Power BI Desktop on Windows outside Docker connecting to `127.0.0.1`-bound services). Validate each diagram.
3. Record ADRs for each material decision.

## 7. Deliverables

- `docs/architecture.md` with diagrams; ADRs; project-state update.

## 8. Acceptance Checks

- Every requirement ID maps to a component and verifying stage.
- Each required technology has an explicit responsibility and limit.
- Diagrams render and validate.
- RAM estimates are labelled as estimates and fit the Stage 04 envelope.

**What falsifies success:** a required technology silently dropped; Power BI assumed to render rasters or reach services without a verified connector.

## 9. Failure and Blocker Handling

If estimates exceed the laptop envelope, present options (fewer services, optional profiles, smaller scope). The user decides.

## 10. State, Completion Report and Handoff

- Update project state and traceability; list Stage 06–08 handoffs.
- Suggested commit subject (propose only): `docs: add solution and data architecture with ADRs`
- Next prompt: `06-data-modelling-and-contracts.prompt.md`. Do not run it automatically.
