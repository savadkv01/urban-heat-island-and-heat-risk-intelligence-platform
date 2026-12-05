# Prompt Pack: Urban Heat Island & Heat-Risk Intelligence Platform

This folder contains a stage-by-stage VS Code GitHub Copilot prompt pack for building the platform interactively. Each stage prompt runs on its own in a fresh Copilot **Agent** chat. Every stage reads the shared contract and project state, asks you to make the material decisions, and waits for your approval before implementing anything.

- Shared contract: [heat-workflow.instructions.md](../instructions/heat-workflow.instructions.md)
- Project state: [project-state.md](../../docs/project-state.md)
- Decision records: [docs/decisions](../../docs/decisions/README.md)

## Project Brief

- **Problem:** identify urban areas experiencing extreme heat and help authorities prioritise remedial cooling actions.
- **Use cases:** heat hotspot mapping, vulnerable-neighbourhood identification, tree-cover and cool-roof intervention screening.
- **Data:** free/open sources (e.g. Landsat surface temperature, ECOSTRESS, Sentinel-2, ERA5/ERA5-Land, NASA POWER, WorldPop, OpenStreetMap, WorldCover, GHSL); Google Earth Engine only as an optional access route. All candidates until verified.
- **AI/ML:** LST analysis, hotspot clustering, vulnerability scoring, heat-risk modelling.
- **Engineering:** satellite raster ingestion, geospatial processing, time-series pipelines, spatial indexing.
- **Stack:** open-source, Docker Compose, Python, Spark + Sedona, Airflow, upstream and local STAC; **Power BI Desktop** for BI.
- **Geography:** UAE preferred if relevant data is available; otherwise decided on evidence in Stage 04.

## How to Invoke a Stage

1. Open this folder as the workspace and start a **new** Copilot Chat in **Agent** mode.
2. Type `/` and pick the stage prompt (e.g. `/01-business-requirements`), or run **`Chat: Run Prompt...`** from the Command Palette.
3. The agent checks prerequisites, explains the stage and asks 2–4 option-based questions at a time.
4. Answer, approve the plan, review diffs and accept the stage outcome.

## Stage Sequence

Each stage depends on all earlier stages being `complete` unless you explicitly waive a prerequisite. **Effort figures are rough estimates** for part-time work, not commitments.

| # | Prompt | Main outputs | Est. effort |
| --- | --- | --- | --- |
| 01 | [Business requirements](01-business-requirements.prompt.md) | requirements, traceability | 0.5–1 day |
| 02 | [Domain and measurement](02-domain-and-measurement.prompt.md) | glossary, measurement spec | 1–2 days |
| 03 | [Source discovery and profiling](03-source-discovery-and-profiling.prompt.md) | source register, profiling report | 2–3 days |
| 04 | [Geography and feasibility pilot](04-geography-and-feasibility-pilot.prompt.md) | AOI, spatial units, pilot report, go/no-go | 2–4 days |
| 05 | [Solution and data architecture](05-solution-and-data-architecture.prompt.md) | architecture, diagrams, ADRs | 1–3 days |
| 06 | [Data modelling and contracts](06-data-modelling-and-contracts.prompt.md) | data model, contracts, BI star schema | 1–3 days |
| 07 | [Governance, ethics and security design](07-governance-ethics-and-security-design.prompt.md) | threat model, licences, publication rules | 1–2 days |
| 08 | [Repository and local infrastructure](08-repository-and-local-infrastructure.prompt.md) | package skeleton, Compose, setup runbook | 2–4 days |
| 09 | [Source ingestion and bronze](09-source-ingestion-and-bronze.prompt.md) | adapters, manifests, tests | 3–5 days |
| 10 | [Raster standardization and silver](10-raster-standardization-and-silver.prompt.md) | LST masking/compositing, silver COGs | 3–5 days |
| 11 | [Spatial indexing and lakehouse](11-spatial-indexing-and-lakehouse.prompt.md) | H3/zonal tables, features, benchmark | 3–5 days |
| 12 | [Heat hazard and hotspot products](12-heat-hazard-and-hotspot-products.prompt.md) | LST anomalies, hotspots, evaluations | 4–8 days |
| 13 | [Exposure and vulnerability scoring](13-exposure-and-vulnerability-scoring.prompt.md) | scores, sensitivity report | 2–4 days |
| 14 | [Heat-risk modelling](14-heat-risk-modelling.prompt.md) | model, spatial CV evaluation, model card | 3–6 days |
| 15 | [Cooling intervention screening](15-cooling-intervention-screening.prompt.md) | priorities, scenario ranges | 3–5 days |
| 16 | [Airflow orchestration and recovery](16-airflow-orchestration-and-recovery.prompt.md) | DAGs, recovery evidence | 2–4 days |
| 17 | [Quality and validation gates](17-quality-and-validation-gates.prompt.md) | gates, quarantine, bad-input proof | 2–3 days |
| 18 | [STAC API and map serving](18-stac-api-and-map-serving.prompt.md) | STAC, tiles, map view, BI views | 2–4 days |
| 19 | [Power BI analytics and reporting](19-power-bi-analytics-and-reporting.prompt.md) | Power BI report, measures, guides | 3–5 days |
| 20 | [Observability, performance and FinOps](20-observability-performance-and-finops.prompt.md) | logs, alerts, resource report | 2–3 days |
| 21 | [Security verification and end-to-end](21-security-verification-and-end-to-end.prompt.md) | scans, e2e and lineage evidence | 2–4 days |
| 22 | [Documentation, portfolio and release](22-documentation-portfolio-and-release.prompt.md) | README, guides, release checklist | 2–3 days |

## Approval Process

- The agent asks about every material decision with 2–4 options, a recommendation and a custom option.
- Evidence-dependent decisions get a bounded probe first, run only with your permission.
- After decisions, the agent proposes a short plan; edits, installs, downloads and long jobs start only after approval.
- Approved decisions become ADRs in `docs/decisions/`; changing one supersedes it and invalidates affected downstream approvals.
- A stage is `complete` only when its acceptance checks pass **and** you accept the outcome.

## Resuming

Start a fresh chat and run the stage listed as active in `docs/project-state.md`. The agent resumes from recorded state and repository evidence, not chat history.

## Git Policy (selected)

**No Git operations unless you specifically ask.** At the end of each stage the agent proposes a truthful commit subject and the exact files to stage. It never uses `git add .`, backdates commits or rewrites history.

## Important Limitation

These prompts **guide** the agent; they are **not a technical permission boundary**. Keep VS Code tool approvals enabled, especially for terminal, Git and network operations, and review every diff.
