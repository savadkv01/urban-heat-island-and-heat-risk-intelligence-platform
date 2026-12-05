---
description: "Stage 02: Teach and document heat-domain concepts and define what each heat, exposure, vulnerability, risk and intervention indicator measures and cannot claim."
agent: "agent"
---

# Stage 02: Domain and Measurement

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md`

**Prerequisites:** Stage 01 `complete`. Otherwise stop and list what is missing.

## 1. Objective, Boundaries and Non-goals

**Objective:** a shared vocabulary and a measurement specification stating, for every MVP capability, the physical or constructed quantity, candidate inputs, formula family, unit, grain, comparability rules, masks, confounders, uncertainty representation and **cannot-claim** statements.

**Non-goals:** final source selection (Stage 03), geography (Stage 04), algorithms and thresholds (Stages 12–15).

## 2. Domain-learning Objective

Teach with examples relevant to hot, arid, coastal cities (and to the fallback geography if one is later chosen):

- **Thermal remote sensing:** brightness temperature vs land-surface temperature; emissivity and why bare sand, asphalt, metal roofs and vegetation differ; atmospheric correction; thermal sensor native resolution vs delivered product grid.
- **Temperature types:** LST (skin), air temperature at 2 m, mean radiant temperature, and composite heat-stress indices (heat index, wet-bulb globe temperature, UTCI). What each needs and which sources can provide it.
- **Surface urban heat island (SUHI):** definitions (urban–rural LST difference, local anomaly vs city mean), the rural-reference problem, and the documented tendency of some arid cities to show daytime surface cool islands relative to desert surroundings (verify with citations before stating).
- **Time:** overpass time (sun-synchronous late-morning vs ISS variable times), day vs night patterns, seasonality, heat-wave events vs climatology.
- **Reanalysis:** what ERA5/ERA5-Land and NASA POWER are, their grid resolutions, and why they cannot resolve neighbourhood variation without downscaling.
- **Exposure and vulnerability:** gridded population as a modelled product; sensitivity (age, health, outdoor work), adaptive capacity (AC access, housing, income); index construction; MAUP and the ecological fallacy.
- **Interventions:** albedo and cool roofs, evapotranspiration and shading from trees, water demand of trees in arid climates, and why surface cooling ≠ pedestrian comfort.
- **Spatial statistics:** spatial autocorrelation, Getis-Ord Gi\*, Local Moran's I, multiple testing.
- **Confounders:** dust/haze and cloud in LST retrievals, irrigation, coastal humidity and sea breeze, sand vs built-up emissivity, construction sites, shadows from towers, anthropogenic heat.
- **Association vs causation.**

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Primary hazard indicator family:** for example
   - (a) Daytime LST anomaly relative to a local reference (recommended start; widely available).
   - (b) Day + night LST (requires night-capable sources such as ECOSTRESS or coarse MODIS/VIIRS).
   - (c) LST plus reanalysis-based heat-stress context at coarse scale.
   - (d) Custom.
2. **Heat-event semantics:** climatological summer composite vs named heat-wave events vs both; how "extreme" is defined (percentile of LST, reanalysis air temperature thresholds).
3. **Vulnerability framework:** for example a hazard × exposure × vulnerability composite, an established social vulnerability-style index adapted to available data, or exposure-only if demographic data is missing.
4. **Uncertainty communication:** valid-observation counts, inter-scene variability, sensitivity ranges for indices, confidence classes.

## 4. Evidence Plan

Web-verify every formula, sensor fact and literature claim with authoritative sources (USGS, NASA Earthdata, ECMWF/Copernicus, ESA, peer-reviewed papers). Record access dates. If a source is blocked, say so and do not rely on it. No data downloads.

## 5. Approval Gate

Present the outline of the glossary and measurement specification, plus the decisions above. Write files after approval.

## 6. Work Steps

1. Write `docs/domain-glossary.md` (sensors and data; temperature types; spatial reference; observation quality; arid/coastal confounders; exposure/vulnerability; spatial statistics; interpretation terms), each row labelled with evidence.
2. Write `docs/measurement-spec.md` with cross-cutting rules and one full row per MVP capability, plus provisional rows for deferred capabilities. Mandatory cannot-claim statements include: LST ≠ air temperature; a hotspot ≠ a health impact; area vulnerability ≠ individual vulnerability; an intervention priority ≠ a design or guaranteed cooling.
3. Record ADRs for the hazard indicator family, heat-event semantics, vulnerability framework and uncertainty communication.
4. Start `docs/domain-knowledge.md` as a learning companion, to be extended at the end of each later stage.

## 7. Deliverables

- `docs/domain-glossary.md`, `docs/measurement-spec.md`, `docs/domain-knowledge.md`
- ADRs; updated project state and requirements traceability

## 8. Acceptance Checks (document review)

- Each MVP row has every field filled, including cannot-claim.
- Every formula and sensor fact is cited with an access date.
- Arid and coastal confounders are addressed.
- No threshold is presented as validated.

**What falsifies success:** an LST product described as air temperature, or an uncited formula.

## 9. Failure and Blocker Handling

If browsing is unavailable, mark facts as `assumption` and request the specific evidence needed; do not fabricate citations.

## 10. State and Completion Report

Update project state and traceability; list measurement open questions for Stages 03–04.

## 11. Handoff

- Suggested commit subject (propose only): `docs: add heat-domain glossary and measurement specification`
- Next prompt: `03-source-discovery-and-profiling.prompt.md`. Do not run it automatically.
