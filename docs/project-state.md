# Project State

> The single source of truth for workflow progress. Stage prompts read this file first and update it at the end of each session.
> Allowed states: `not started`, `in progress`, `blocked`, `awaiting approval`, `complete`. Mark a stage `complete` only when the user accepts its outcome.
> Creating the prompt pack approved **no** project decisions.

## Workflow Settings

| Setting | Value | Source |
| --- | --- | --- |
| Workflow granularity | 22 stages (one prompt per stage) | User selection during prompt-pack generation (2026-12-05) |
| Learning interaction | Guided explanations with approval at each material decision | User selection during prompt-pack generation |
| Git policy | No Git operations unless the user specifically asks; agent proposes commits only | User selection during prompt-pack generation |
| Technology frame | Python, Spark + Sedona, Airflow, upstream and local STAC, Docker Compose; Power BI Desktop as BI layer | User selection during prompt-pack generation |

## Active Stage

- **Active stage:** none (Stage 01 complete)
- **Next action:** run `02-domain-and-measurement` when ready. It is not started automatically.

## Stage Status

| # | Stage | Status | Approved outputs / evidence | Notes |
| --- | --- | --- | --- | --- |
| 01 | Business requirements | complete | [requirements.md](requirements.md); ADRs [0001](decisions/0001-audience-and-mvp-priorities.md), [0002](decisions/0002-cadence-and-heat-wave-scope.md), [0003](decisions/0003-acceptance-frameworks-and-non-goals.md) | Outline approved and outcome accepted by the user 2026-12-05 |
| 02 | Domain and measurement | not started | — | — |
| 03 | Source discovery and profiling | not started | — | — |
| 04 | Geography, spatial units and feasibility pilot | not started | — | — |
| 05 | Solution and data architecture | not started | — | — |
| 06 | Data modelling and contracts | not started | — | — |
| 07 | Governance, ethics and security design | not started | — | — |
| 08 | Repository and local infrastructure | not started | — | — |
| 09 | Source ingestion and bronze | not started | — | — |
| 10 | Raster standardization and silver | not started | — | — |
| 11 | Spatial indexing and lakehouse | not started | — | — |
| 12 | Heat hazard and hotspot products | not started | — | — |
| 13 | Exposure and vulnerability scoring | not started | — | — |
| 14 | Heat-risk modelling | not started | — | — |
| 15 | Cooling intervention screening | not started | — | — |
| 16 | Airflow orchestration and recovery | not started | — | — |
| 17 | Quality and validation gates | not started | — | — |
| 18 | STAC API and map serving | not started | — | — |
| 19 | Power BI analytics and reporting | not started | — | — |
| 20 | Observability, performance and FinOps | not started | — | — |
| 21 | Security verification and end-to-end reproducibility | not started | — | — |
| 22 | Documentation, portfolio and release | not started | — | — |

## Approved Requirements

See [requirements.md](requirements.md). Summary:

- **Audience:** urban-planning analyst preparing prioritisation evidence for an authority (ADR 0001).
- **MVP:** heat hotspot mapping + exposure/vulnerability scoring + first-cut cooling-intervention screening. Heat-risk ML is Increment 1; multi-year trends come later (ADR 0001).
- **Cadence:** annual summer-season assessment. Heat-wave event analysis is deferred to a later increment (ADR 0002).
- **Outputs:** ranked unit list, maps, Power BI Desktop report, methodology note, intervention shortlist, data extract (ADR 0003).
- **Acceptance:** separate reliability (R1–R5) and analytical (A1–A6) criteria, all proposed targets (ADR 0003).

## Unresolved Decisions

Carried in from the pre-project feasibility discussion (desk research, 2026-12-05; **not** approved decisions):

- **Geography:** UAE preferred; final choice depends on Stage 03–04 evidence of neighbourhood-scale boundaries and demographic data. Fallback geography to be chosen in Stage 04 if UAE data is insufficient.
- **Neighbourhood vulnerability data:** public access to sub-emirate demographic variables (e.g. Statistics Centre Abu Dhabi census tables) was **not confirmed**. WorldPop lists UAE 100 m population and age/sex grids (modelled, CC BY 4.0; verified listing 2026-12-05). Stage 03 must verify.
- **Heat measurement:** candidate LST sources (Landsat C2 L2 ST at 30 m product grid; ECOSTRESS 70 m) versus coarse context (ERA5-Land ≈ 9 km hourly; NASA POWER ≈ 0.5° meteorology). Day/night coverage and summer dust/haze effects unmeasured.
- **Intervention feasibility inputs:** building/roof footprints, pervious open space, utilities and irrigation constraints not yet sourced.
- **Google Earth Engine:** optional access route only; non-commercial tier eligibility and quotas to be checked before any use.
- **From Stage 01:** day vs night LST, exact summer window and compositing rules (Stages 02/04); spatial unit, neighbourhood vs H3 fallback (Stage 04); reference evidence for hotspot agreement A1 (Stages 03/12); laptop budget and refresh deadline (Stages 05/20); redistribution terms for the data extract (Stage 07).
- **Power BI:** spatial visual choice, raster display approach, and whether anything is published beyond Power BI Desktop (licensing and public-exposure risk) are open (Stages 05, 07, 19).

## Invalidated Approvals

_None._

## Evidence Links

_None yet._

## Checks Run

| Date | Stage | Command / review | Environment | Result |
| --- | --- | --- | --- | --- |
| 2026-12-05 | 01 | Document review against the Stage 01 acceptance checks | Manual review | Pass: every capability is MVP or deferred; each criterion names its evidence and owning stage; reliability and analytical criteria are separate; no threshold is claimed as achieved |

## Blockers

_None._
