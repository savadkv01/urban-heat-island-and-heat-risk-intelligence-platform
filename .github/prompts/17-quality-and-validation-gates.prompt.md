---
description: "Stage 17: Consolidate executable quality contracts and promotion gates across bronze, silver, gold, models and BI exports, with quarantine and proof that bad inputs cannot reach serving."
agent: "agent"
---

# Stage 17: Quality and Validation Gates

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/architecture.md`, `docs/data-model.md`, contracts, Stage 09–16 outputs and existing tests

**Prerequisites:** Stages 01–16 `complete` or explicitly waived. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** layered, auditable quality gates with warn/fail/quarantine behaviour, consolidating checks earlier stages already built.

**Non-goals:** replacing analytical evaluation (Stages 12–15) with data-quality checks.

## 2. Domain-learning Objective

Explain the difference between data integrity checks, analytical validation and model monitoring; drift in inputs (e.g. new sensor, QA changes, population version change) and in model features.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Quality library:** e.g. Great Expectations (GX Core), pandera, or Soda — verify current licences first; raster checks via rasterio/COG validation.
2. **Severity policy:** which checks block promotion vs warn.
3. **Model gates:** minimum validation metric vs baseline, feature drift thresholds, required model card.
4. **BI export gates:** schema/contract tests, row-count reconciliation, sensitive-field checks (Stage 07 rules).

## 4. Evidence Plan

Inject deliberately bad inputs (wrong CRS, all-masked scene, out-of-range LST, missing indicator, duplicated unit, leaked sensitive field) and show each is caught.

## 5. Approval Gate

Approve gate list and severities before implementation.

## 6. Work Steps

1. Gates per layer: bronze (checksum, open, CRS/QA presence), silver (grid, ranges, masks, valid fraction), gold (coverage, `insufficient_evidence`, score traceability, hotspot significance metadata), model (metrics vs baseline, drift), BI export (contracts, sensitivity).
2. Append results to a `quality_results` table; quarantine failures.
3. Copy gold quality summaries into STAC Item properties and BI export metadata.
4. Tests for each gate; run immediately.
5. `docs/quality-gates.md`.

## 7. Deliverables

- Gate code, tests, quality docs, bad-input evidence, ADRs, project-state update.

## 8. Acceptance Checks

- Every injected bad input is caught at the intended gate and quarantined.
- No product with insufficient evidence is published as "no heat" or "low risk".

**What falsifies success:** a bad input reaching STAC or Power BI exports.

## 9. Failure and Blocker Handling

If a gate cannot be implemented with the chosen library, propose an alternative and let the user decide.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(quality): add layered quality gates and quarantine`
- Next prompt: `18-stac-api-and-map-serving.prompt.md`. Do not run it automatically.
