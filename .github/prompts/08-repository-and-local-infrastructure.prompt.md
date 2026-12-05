---
description: "Stage 08: Establish the Python package, configuration, pinned dependencies, tests, linting and Docker Compose profiles, verified on Windows/WSL2, plus Power BI Desktop connectivity."
agent: "agent"
---

# Stage 08: Repository and Local Infrastructure

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/architecture.md`, `docs/data-model.md`, `docs/governance-security.md`, `docs/feasibility-pilot.md`

**Prerequisites:** Stages 01–07 `complete`. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** a reproducible skeleton: reusable package, configuration, tests, linting, Docker Compose with profiles, persistent volumes, health checks and resource limits; a setup runbook.

**Non-goals:** ingestion or product logic (Stages 09+).

## 2. Domain-learning Objective

Explain why GDAL/PROJ versions must be consistent across containers; why bind mounts from NTFS into Linux containers are slow; and how Power BI Desktop on Windows reaches services in Docker Desktop/WSL2 (port publishing on `127.0.0.1`, drivers/connectors).

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Python version and dependency manager** (e.g. uv, pip-tools, Poetry) and lock strategy compatible with Airflow constraints, PySpark, Sedona, rasterio/GDAL and ML libraries.
2. **Repository location and data root:** inside the WSL2 distro (recommended for performance) vs Windows filesystem; implications for Power BI file-based sources.
3. **Image strategy:** one shared base image vs per-service images; baking Spark jars (Sedona, Delta/Iceberg) into images.
4. **Profiles:** `core`, `serving`, `ml`, `monitoring`; which are on by default.

## 4. Evidence Plan

Check current official compatibility matrices; after approval, run a bounded smoke test measuring idle and loaded memory per profile.

## 5. Approval Gate

Approve the plan, including any installation, before making changes.

## 6. Work Steps

1. Package skeleton (e.g. `src/<package>/` with `ingest`, `raster`, `spatial`, `heat`, `vulnerability`, `models`, `interventions`, `publish`, `quality`), `tests/`, `config/`, lint/format/type-check configuration.
2. `.gitignore` covering data roots, venvs, caches, `.env`, `*.pbix` (unless an approved data-free policy allows otherwise).
3. `.env.example` with placeholders only.
4. Docker Compose with profiles, named volumes, health checks, memory limits, services bound to `127.0.0.1`.
5. First focused test (e.g. config loading) and a container smoke test; run them immediately.
6. Verify a Power BI Desktop connection to the serving database or export folder with a trivial table (the user performs the Desktop step; the agent provides instructions and records the result).
7. `docs/runbooks/setup.md` covering clean start, teardown without volume loss, and troubleshooting.

## 7. Deliverables

- Package skeleton, tests, Compose file, `.env.example`, setup runbook, ADRs, project-state update.

## 8. Acceptance Checks

- Clean `docker compose --profile core up` reaches healthy; teardown keeps volumes.
- Tests and linters pass.
- No secrets or bulk data tracked.
- Measured memory per profile recorded against the Stage 05 estimate.
- Power BI connectivity result recorded (success or documented blocker).

**What falsifies success:** services bound to `0.0.0.0` without approval; unpinned GDAL/Python mismatch between services.

## 9. Failure and Blocker Handling

If constraints conflict (e.g. Airflow vs PySpark Python versions), present options and let the user decide.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `build: add package skeleton, compose profiles and setup runbook`
- Next prompt: `09-source-ingestion-and-bronze.prompt.md`. Do not run it automatically.
