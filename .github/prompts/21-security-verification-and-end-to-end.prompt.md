---
description: "Stage 21: Verify security, licensing and ethics controls, then validate end-to-end reproducibility: clean-environment demo, real-data sample, reruns, recovery, quality rejection and lineage."
agent: "agent"
---

# Stage 21: Security Verification and End-to-End Reproducibility

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md` (traceability), `docs/governance-security.md`, `docs/quality-gates.md`, all stage outputs

**Prerequisites:** Stages 01–20 `complete` or explicitly waived. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** evidence that approved controls work and that the platform reproduces its results from a clean environment.

**Non-goals:** claiming production-scale reliability or analytical accuracy beyond evaluated evidence.

## 2. Domain-learning Objective

Explain why synthetic fixtures prove code paths but not science; how lineage answers "which scenes, population version, weights and model produced this neighbourhood's priority?"; and why reproducibility of ML requires data snapshots, seeds and pinned versions.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Scanning tools** for secrets, dependencies and images (open-source; verify licences).
2. **Demo scope:** network-free tiny demo in CI vs opted-in live real-data sample.
3. **CI provider usage:** e.g. GitHub Actions for lint/test/demo only (no live downloads), if the user approves CI.
4. **Residual-risk acceptance:** which open risks the user accepts for release.

## 4. Evidence Plan

Run scans and the end-to-end checks; record hardware, versions, commands and results.

## 5. Approval Gate

Approve the verification plan before running scans or adding CI.

## 6. Work Steps

1. Security: secret, dependency and image scans; credential redaction tests; bind-address and least-privilege checks; review STAC links, BI artefacts and fixtures for leakage or restricted data.
2. Licensing and ethics: attribution present on map view, Power BI and docs; vulnerability publication rules enforced; OSM/ODbL handling verified.
3. Lineage query from a published neighbourhood priority back to bronze inputs, population version, weights version and model version.
4. End-to-end: clean-environment tiny demo; approved real-data sample; incremental rerun with no duplicates; failure recovery; backfill; deliberately bad input rejected.
5. Requirement traceability check: every requirement has evidence or an explicit unverified note.
6. `docs/verification-report.md`.

## 7. Deliverables

- Scan configs, CI (if approved), verification report, residual-risk register, ADRs, project-state update.

## 8. Acceptance Checks

- No high-severity unresolved findings without an accepted residual-risk entry.
- Lineage query succeeds.
- Clean-environment demo passes.
- Traceability complete.

**What falsifies success:** fabricated results; synthetic-fixture success presented as scientific validation.

## 9. Failure and Blocker Handling

Record failing checks honestly; propose fixes or risk acceptance; the user decides.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `test: add security verification and end-to-end reproducibility evidence`
- Next prompt: `22-documentation-portfolio-and-release.prompt.md`. Do not run it automatically.
