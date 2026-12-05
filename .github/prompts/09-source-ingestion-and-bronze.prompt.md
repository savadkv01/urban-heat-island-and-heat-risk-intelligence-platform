---
description: "Stage 09: Implement reusable adapters for approved raster, reanalysis, population, boundary and building sources into an immutable bronze layer with manifests, retries and secure auth."
agent: "agent"
---

# Stage 09: Source Ingestion and Bronze

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/source-register.md`, `docs/feasibility-pilot.md`, `docs/architecture.md`, `docs/data-model.md`, `docs/governance-security.md`

**Prerequisites:** Stages 01–08 `complete`. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** reusable, tested adapters that acquire the approved MVP sources for the approved scope into bronze with provenance.

**Non-goals:** reprojection, masking or compositing (Stage 10); vector cleaning (Stage 11).

## 2. Domain-learning Objective

Explain: STAC item/asset semantics for Landsat C2 L2 (ST band, QA_PIXEL, scale/offset); Earthdata authentication for ECOSTRESS; CDS request queues and NetCDF/GRIB for ERA5; NASA POWER request limits; why a windowed AOI subset is not a raw original and what provenance must be kept to replay it.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **MVP source subset and order** to implement first (recommend: LST source → population → boundaries → reanalysis → buildings/land cover).
2. **Retention:** full assets vs AOI windows + headers; how much bronze to keep within the disk budget.
3. **Reanalysis retrieval form:** hourly vs daily aggregates; variables (2 m temperature, dewpoint, wind, radiation); area vs point time series.
4. **Vector snapshots:** OSM via extract file vs Overpass; snapshot date policy.

## 4. Evidence Plan

Use the Stage 03 profiling results; any new live retrieval stays within the approved budget.

## 5. Approval Gate

Approve the adapter plan and budget before implementing or downloading.

## 6. Work Steps

1. Adapters with spatial/date filters, pagination, bounded retries with backoff, rate-limit handling, resumable downloads, checksums and per-item manifests (source ID, provider, sanitized href, bytes, checksum, access time).
2. Secrets from environment/credential store only; redact signed URLs and tokens from logs and manifests.
3. Tests with recorded fixtures (network-free): pagination, retry, duplicate ingestion, interrupted download, manifest determinism. Run the first test immediately after the first adapter.
4. An opt-in live test marked separately.
5. Ingest the approved scope; record bytes, time and failures.

## 7. Deliverables

- Adapter modules, tests, bronze manifests, ingestion report in `docs/ingestion-report.md`, project-state update.

## 8. Acceptance Checks

- Re-running ingestion produces no duplicates and identical manifests.
- No secrets in logs or manifests (grep check).
- Bytes within budget; gaps recorded rather than silently skipped.

**What falsifies success:** missing scenes reported as "no heat"; tokens in manifests.

## 9. Failure and Blocker Handling

If a provider is unavailable or rate-limits, record it, use an approved fallback only, and report.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(ingest): add source adapters and bronze manifests`
- Next prompt: `10-raster-standardization-and-silver.prompt.md`. Do not run it automatically.
