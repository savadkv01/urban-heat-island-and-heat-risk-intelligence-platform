---
description: "Stage 14: Frame and build the heat-risk ML model with spatial cross-validation, baselines, explainability, model versioning and honest limits; no GPU, no causal or health claims."
agent: "agent"
---

# Stage 14: Heat-Risk Modelling

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md`, `docs/measurement-spec.md`, `docs/data-model.md`, `docs/governance-security.md`, Stage 11–13 outputs

**Prerequisites:** Stages 01–13 `complete` or explicitly waived. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** a reproducible ML model whose prediction target is explicitly defined, validated with spatially aware methods against a simple baseline, and explained.

**Non-goals:** weather forecasting; health-outcome prediction without approved data; causal effect estimation (unless separately approved with stated assumptions); deep learning or GPU.

## 2. Domain-learning Objective

Explain: what "heat-risk prediction" can mean and the data each needs; spatial autocorrelation and why random K-fold CV leaks; spatial block/group CV; target leakage (e.g. using LST-derived features to predict LST); baselines (mean, linear regression); gradient boosting; SHAP/partial dependence as **associational** explanations; model cards.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Prediction target** — options:
   - (a) Regress per-cell seasonal LST (or anomaly) from urban-form and land-cover features (recommended: supports driver analysis and what-if screening for Stage 15).
   - (b) Classify persistent hotspot membership.
   - (c) Predict a composite risk class (hazard × exposure × vulnerability) — note circularity risk.
   - (d) Custom.
2. **Model family and baseline:** linear/regularised baseline + gradient boosting (e.g. LightGBM or scikit-learn HistGradientBoosting).
3. **Validation design:** spatial block size or grouping by spatial unit; temporal hold-out season; metrics (MAE/RMSE/R² for regression; PR-AUC/F1 for classification).
4. **Tracking:** MLflow service vs file-based runs (as decided in Stage 05).

## 4. Evidence Plan

Train baseline and candidate on the approved scope with spatial CV; report metrics with variability across folds before asking for acceptance.

## 5. Approval Gate

Approve target, features, validation and metrics before training at scale; accept the model after the evaluation report.

## 6. Work Steps

1. Feature pipeline from Stage 11 tables (versioned feature list; leakage review).
2. Training/evaluation module with seeds, spatial CV, baseline comparison, calibration (if classification).
3. Explainability (SHAP or permutation importance; partial dependence) labelled associational.
4. Model artefact and metadata (version, data snapshot, features, metrics) stored per Stage 06; predictions written to gold.
5. Tests: deterministic training on fixture, leakage guard (no target-derived features), spatial-fold assignment. Run immediately.
6. `docs/evaluation/heat-risk-model.md` and a model card.
7. ADRs; traceability.

## 7. Deliverables

- Model code, tests, artefacts, predictions, evaluation report, model card, ADRs, project-state update.

## 8. Acceptance Checks

- Model beats baseline under spatial CV by the approved margin, or the result is reported honestly as not beating it.
- Metrics include fold variability.
- Model card states intended use, limits and fairness considerations (uneven input quality across neighbourhoods).

**What falsifies success:** random-split metrics reported as performance; SHAP presented as causal; predictions outside the training domain without flags.

## 9. Failure and Blocker Handling

If the model does not beat the baseline, offer: simplify target, revise features, use the baseline, or defer ML. The user decides.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(models): add heat-risk model with spatial cross-validation and model card`
- Next prompt: `15-cooling-intervention-screening.prompt.md`. Do not run it automatically.
