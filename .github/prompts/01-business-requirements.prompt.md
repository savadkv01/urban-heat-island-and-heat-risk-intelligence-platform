---
description: "Stage 01: Define users, decision workflow, business questions, capability priorities, MVP boundaries, non-goals and measurable acceptance criteria for the heat-risk platform."
agent: "agent"
---

# Stage 01: Business Requirements

## Required Context

Read these files explicitly before doing anything else.

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)

**Prerequisites:** none. If `docs/requirements.md` already exists, treat this as a revision: read it, identify what would change and which downstream approvals that invalidates.

## 1. Objective, Boundaries and Non-goals

**Objective:** agree who the platform serves, which decisions it supports and how success is measured, before any data or technology choice.

**Non-goals for this stage:**
- Selecting a geography, data sources, algorithms, ML models or architecture (Stages 03–05).
- Writing code or downloading data.

## 2. Domain-learning Objective

Explain briefly:
- The IPCC-style risk framing: **risk = hazard × exposure × vulnerability**, and how it maps onto the use cases (hotspots = hazard; population = exposure; sensitivity and adaptive capacity = vulnerability).
- Why urban heat decisions differ by time scale: long-term planning (tree canopy, cool roofs, urban form) versus operational heat-wave response (cooling centres, alerts). This platform is expected to serve **planning**, not real-time alerting, unless the user decides otherwise.
- Why platform reliability (freshness, idempotency, recovery) and analytical validity (agreement with reference evidence) are separate acceptance families.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait for each answer.

1. **Primary audience and framing:** for example
   - (a) Urban-planning analyst preparing prioritisation evidence for an authority (recommended).
   - (b) Public-facing heat map for residents.
   - (c) Engineering portfolio showcase with an analyst narrative.
   - (d) Custom.
   Explain how public-facing framing raises ethics and publication constraints (Stage 07).
2. **Capability priority and MVP set:** the user ranks:
   1. Heat hotspot mapping (LST-based hazard)
   2. Exposure and vulnerability scoring by neighbourhood
   3. Heat-risk modelling (ML)
   4. Cooling intervention screening (tree cover, cool roofs, other)
   5. Multi-year heat trend indicators
   Recommend an MVP of (1) + (2) + a first cut of (4), with (3) as a modelling increment. Explain that (2) and (4) depend on data that may not exist publicly at neighbourhood scale.
3. **Decision outputs:** what an authority user needs to receive, e.g. a ranked list of neighbourhoods, maps, a Power BI report, a methodology note. Power BI Desktop is the preferred BI layer (already selected in the project frame); this question is about **content**, not tool choice.
4. **Cadence:** annual summer assessment, seasonal, or monthly; and whether a heat-wave event analysis is in scope.

## 4. Evidence Plan

No probe. Where the user asks what is realistic, answer from general domain knowledge labelled as **assumption** and defer verification to Stages 03–04.

## 5. Approval Gate

Present a draft requirements outline (personas, questions, priorities, MVP, non-goals, acceptance criteria). Write files only after the user approves the outline.

## 6. Work Steps

1. Write `docs/requirements.md` with: context, personas, decision workflow, business questions, capability priority, MVP, later increments, non-goals, reliability criteria, analytical criteria, assumptions/open questions and a requirement-to-stage traceability table.
2. Required non-goals to propose (user may amend): no health-outcome or mortality prediction without approved health data; no building-level engineering prescriptions; no causal attribution; no real-time alerting; no claim that LST equals air temperature or human heat stress; no endorsement claims.
3. Acceptance criteria as **proposed targets** with verification evidence, for example:
   - Reliability: reruns produce no duplicate published products; a failed task recovers; a refresh deadline is defined later.
   - Analytical: hotspot products agree with independent reference evidence (station data or alternative sensors) by a metric decided in Stage 12; vulnerability scores report sensitivity to weighting; ML models beat a stated baseline under spatial cross-validation; each output reports coverage and uncertainty.
4. Record ADRs for audience, MVP priorities and acceptance frameworks.

## 7. Deliverables

- `docs/requirements.md`
- ADRs (e.g. `0001-audience-and-mvp-priorities.md`, `0002-cadence.md`, `0003-acceptance-frameworks-and-non-goals.md`)
- Updated `docs/project-state.md`

## 8. Acceptance Checks (document review)

- Every capability is either MVP or explicitly deferred.
- Every acceptance criterion names its verification evidence and owning stage.
- Reliability and analytical criteria are separate.
- No numeric threshold is presented as achieved.

**What falsifies success:** a vague criterion like "accurate heat map", or an MVP that silently assumes neighbourhood data exists.

## 9. Failure and Blocker Handling

If the user cannot decide the audience or MVP, record the open question in project state and keep the stage `in progress`.

## 10. State and Completion Report

Update project state (status, approved outputs, unresolved decisions). Report the approved MVP and open questions for Stages 02–04.

## 11. Handoff

- Suggested commit subject (propose only): `docs: add approved business requirements and traceability`
- Next prompt: `02-domain-and-measurement.prompt.md`. Do not run it automatically.
