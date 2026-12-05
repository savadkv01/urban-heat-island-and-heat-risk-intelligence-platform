---
description: "Stage 10: Implement LST scaling, QA/cloud/dust masking, grid alignment, reprojection, resampling, seasonal composites, valid counts, optical indices and reanalysis regridding into silver COGs."
agent: "agent"
---

# Stage 10: Raster Standardization and Silver

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/measurement-spec.md`, `docs/feasibility-pilot.md`, `docs/architecture.md`, `docs/data-model.md`, Stage 09 outputs

**Prerequisites:** Stages 01–09 `complete`. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** analysis-ready, grid-aligned silver rasters with masks and valid-observation counts.

**Non-goals:** hotspot statistics or scores (Stages 12–15).

## 2. Domain-learning Objective

Explain: applying scale/offset to get Kelvin then °C; QA bit decoding (cloud, cloud shadow, dilated cloud, cirrus) and ST uncertainty bands; why dust/haze can bias LST; continuous vs categorical resampling; why upsampling ERA5 to 30 m does **not** add information; harmonising Landsat 8 and 9 and mixing sensors with different overpass times; NDVI and broadband albedo approximations from Sentinel-2 or Landsat.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Masking rules:** which QA classes to mask, ST uncertainty threshold, extra haze/outlier screening (e.g. per-scene z-score) — with measured effect on valid counts.
2. **Compositing:** per-season median vs mean vs percentile (e.g. 90th for "hot" conditions); minimum valid observations per pixel.
3. **Multi-sensor policy:** Landsat only vs Landsat + ECOSTRESS (separate products by time of day) vs fusion (not recommended for MVP).
4. **Reanalysis handling:** keep native grid as context rasters vs regrid with explicit "coarse context" labelling; no statistical downscaling unless separately approved.

## 4. Evidence Plan

Run masking and compositing options on the Stage 04 control/hotspot areas; report valid counts and value distributions before asking for decisions.

## 5. Approval Gate

Approve rules and plan before full processing.

## 6. Work Steps

1. Reusable functions for scaling, masking, reprojection to the approved CRS/grid, compositing, valid counts, variability, NDVI/albedo proxies; windowed processing with memory bounds. Use established libraries (rasterio, rioxarray, odc-stac where approved).
2. Write silver COGs with metadata (units, scale, nodata, source IDs).
3. Tests: misalignment, missing band, fully masked pixel → nodata (not zero), unit conversion, categorical resampling. Run immediately after the first function.
4. Validate COGs.

## 7. Deliverables

- Raster modules, tests, silver outputs, `docs/methodology/raster-preprocessing.md`, ADRs, project-state update.

## 8. Acceptance Checks

- All silver rasters share the target grid exactly.
- LST values in plausible physical ranges; masked pixels are nodata.
- Valid counts stored alongside composites.
- COG validation passes.

**What falsifies success:** zeros where data were masked; ERA5 regridded rasters presented as fine-scale temperature.

## 9. Failure and Blocker Handling

If valid coverage is too low for some seasons, flag them as insufficient evidence and let the user decide on scope changes.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(raster): add LST standardisation, masking and seasonal composites`
- Next prompt: `11-spatial-indexing-and-lakehouse.prompt.md`. Do not run it automatically.
