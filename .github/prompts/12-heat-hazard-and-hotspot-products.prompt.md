---
description: "Stage 12: Deliver heat hazard products: seasonal LST anomalies, SUHI metrics, statistically tested hotspot clusters, optional heat-wave and multi-year trend indicators, each with evaluation."
agent: "agent"
---

# Stage 12: Heat Hazard and Hotspot Products

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md`, `docs/measurement-spec.md`, `docs/feasibility-pilot.md`, `docs/data-model.md`, `docs/governance-security.md`, Stage 10–11 outputs

**Prerequisites:** Stages 01–11 `complete`. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** gold heat hazard products, delivered in increments with per-product acceptance:
1. Seasonal LST composite and LST anomaly (per pixel and per unit).
2. SUHI/reference-based intensity metric.
3. Hotspot clusters (statistically tested).
4. Optional: heat-wave event products and multi-year trend indicators (if in MVP).

**Non-goals:** health impact, air-temperature claims, causal attribution.

## 2. Domain-learning Objective

Explain per increment: reference choice for anomalies (city mean, land-cover-stratified mean, rural/desert ring) and its arid-city pitfalls; Getis-Ord Gi\* vs Local Moran's I vs density-based clustering (DBSCAN/HDBSCAN) on hot pixels; spatial weights; multiple-testing correction (FDR); scale dependence; persistence across seasons; trend estimation (e.g. Theil–Sen with Mann–Kendall) and minimum series length.

## 3. Decision Checkpoints (per increment)

Ask at most 2–4 related questions per interaction and wait.

1. **Method:** e.g. anomaly vs city mean (a), stratified anomaly (b), percentile class (c).
2. **Hotspot method and parameters:** Gi\* with FDR on H3 cells (recommended) vs LISA vs HDBSCAN; spatial weights; significance level; persistence rule across seasons.
3. **Masks/exclusions:** water, large bare desert, active construction, airports/industrial flagged separately.
4. **Evaluation design:** independent references (station air-temperature contrasts, coarse MODIS/VIIRS LST consistency, ECOSTRESS different-time comparison), control sites from Stage 04, metrics and tolerance.

## 4. Evidence Plan

Run candidate methods on control and expected-hotspot areas; report measured results and failures before asking for threshold acceptance.

## 5. Approval Gate

Approve method, rule and evaluation plan per increment before implementing; then obtain **product acceptance** before starting the next increment.

## 6. Work Steps (per increment)

1. Measurement contract in `docs/methodology/<product>.md` (inputs, formula, masks, thresholds, units, uncertainty fields, cannot-claim).
2. Reusable functions in the package (PySAL/esda or equivalent established libraries); gold rasters and per-unit tables per Stage 06 contracts, including coverage and an `insufficient_evidence` status.
3. Tests: synthetic hot cluster detected; random field yields ~FDR-level false positives; fully masked units → `insufficient_evidence`; threshold edges. Run immediately.
4. Run on approved scope; write `docs/evaluation/<product>.md` with metrics, maps, failure examples and limitations.
5. ADRs; traceability updates.

## 7. Deliverables

Per product: methodology, code, tests, gold outputs, evaluation report, ADRs, project-state update.

## 8. Acceptance Checks

- Tests pass; controls within tolerance.
- Hotspots reported with significance and multiple-testing correction.
- Low-coverage units marked `insufficient_evidence`, not "cool".
- Cannot-claim statements present.

**What falsifies success:** LST hotspots labelled as air temperature or health risk; uncorrected multiple tests; zeros for masked areas.

## 9. Failure and Blocker Handling

If a product fails, offer: revise method, narrow scope, mark experimental, or defer. The user decides; record an ADR.

## 10. State, Completion Report and Handoff

- Suggested commit subject per increment (propose only): `feat(heat): add <product> with evaluation and measurement contract`
- Next prompt: `13-exposure-and-vulnerability-scoring.prompt.md`. Do not run it automatically.
