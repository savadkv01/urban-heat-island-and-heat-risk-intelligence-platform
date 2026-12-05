---
description: "Stage 16: Orchestrate package entry points with Airflow: season/event runs, bounded concurrency, retries, backfills, model retraining triggers, safe publication and demonstrated recovery."
agent: "agent"
---

# Stage 16: Airflow Orchestration and Recovery

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/architecture.md`, `docs/data-model.md`, Stage 09–15 outputs

**Prerequisites:** Stages 01–15 `complete` or explicitly waived. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** DAGs that call tested package entry points for ingestion, silver, spatial, heat, vulnerability, model and intervention steps, with safe publication and proven recovery.

**Non-goals:** business logic in DAGs; passing rasters through XCom.

## 2. Domain-learning Objective

Explain: data-interval semantics for seasons and heat-wave events; idempotent tasks; backfill vs catchup; pools for raster vs Spark vs ML work; retraining triggers (new season, feature change) vs scheduled retraining; refresh semantics for Power BI consumers.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **DAG decomposition:** one DAG per layer vs per product vs per season.
2. **Concurrency and pools** within the measured laptop envelope.
3. **Freshness/refresh semantics:** when gold and BI exports are considered fresh; how Power BI refresh is triggered (manual in Desktop, documented).
4. **Model lifecycle:** retrain on new season vs manual approval before promoting a model version.

## 4. Evidence Plan

Run a controlled failure and recovery after implementation; measure durations.

## 5. Approval Gate

Approve the DAG plan before implementation.

## 6. Work Steps

1. DAGs with retries, timeouts, pools and checkpoints; tasks pass identifiers and paths only.
2. Ordered publication: stage → validate → promote → index/export; guard against concurrent double publication.
3. Backfill for historical seasons.
4. Tests: DAG import/integrity, task callables tested in the package. Run immediately.
5. Demonstrate failure → retry/recovery → rerun with no duplicate outputs; record evidence.
6. `docs/runbooks/orchestration.md`.

## 7. Deliverables

- DAGs, tests, runbook, recovery evidence, ADRs, project-state update.

## 8. Acceptance Checks

- DAG integrity tests pass.
- Rerun after recovery produces zero duplicate published products.
- A concurrent second run cannot double-publish (shown).

**What falsifies success:** domain logic inside DAG files; XCom carrying arrays.

## 9. Failure and Blocker Handling

If resource contention appears, reduce concurrency or split DAGs; present options to the user.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(orchestration): add Airflow DAGs with recovery and backfill evidence`
- Next prompt: `17-quality-and-validation-gates.prompt.md`. Do not run it automatically.
