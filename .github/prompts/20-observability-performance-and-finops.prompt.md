---
description: "Stage 20: Add structured logs, metrics, local alerts and runbooks, and measure actual bytes, disk, runtime, memory and CPU per unit of work with budget guardrails and safe cleanup."
agent: "agent"
---

# Stage 20: Observability, Performance and FinOps

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/architecture.md`, `docs/feasibility-pilot.md` (budgets), Stage 16–19 outputs

**Prerequisites:** Stages 01–19 `complete` or explicitly waived. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** operational visibility (correlated logs, metrics, alerts, runbooks) and measured resource economics per meaningful unit (e.g. per km² per season), with guardrails and safe cleanup.

**Non-goals:** 24/7 service claims from a laptop; invented cloud bills.

## 2. Domain-learning Objective

Explain heat-pipeline-specific signals: per-season valid coverage, scenes rejected by QA, source API errors and quotas, model metric drift, BI export freshness; why runtime ≠ CPU time; caching/chunking/partitioning trade-offs for rasters.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Monitoring stack:** optional Prometheus/Grafana profile vs logs + Airflow UI + file metrics only.
2. **Alerts:** which conditions (failure, freshness breach, coverage below threshold, disk usage) and channel (local only).
3. **Benchmarks:** which workloads and units to measure; which optimisation options to compare (e.g. COG block size, chunking, cache, partitioning).
4. **Cleanup and retention guardrails:** what may be deleted automatically vs protected (manifests, provenance, published releases).

## 4. Evidence Plan

Measure agreed workloads with recorded commands, environment and versions.

## 5. Approval Gate

Approve plan before adding services or running benchmarks.

## 6. Work Steps

1. Structured logs with run/task correlation IDs and no secrets; low-cardinality metrics.
2. Alerts and runbooks; test one alert and recovery.
3. Benchmarks and a resource report (`docs/performance-finops.md`): downloaded bytes, disk growth, runtime, peak memory, CPU time per unit; hypothetical cloud-cost estimate kept clearly separate and labelled.
4. Budget guardrails (pre-flight checks) and safe cleanup commands with protection rules.
5. Tests for guardrails and redaction; run immediately.

## 7. Deliverables

- Logging/metrics config, alerts, runbooks, performance/FinOps report, guardrails, ADRs, project-state update.

## 8. Acceptance Checks

- One alert fired and recovered (evidence recorded).
- Measurements reproducible from recorded commands.
- Cleanup cannot delete protected artefacts (test).

**What falsifies success:** estimates presented as measurements; credentials in logs.

## 9. Failure and Blocker Handling

If monitoring exceeds the RAM envelope, keep it optional or drop it; the user decides.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(ops): add observability, runbooks and measured resource report`
- Next prompt: `21-security-verification-and-end-to-end.prompt.md`. Do not run it automatically.
