---
description: "Stage 15: Screen and prioritise candidate cooling interventions (tree cover, cool roofs, others) with feasibility constraints, cited effect ranges, multi-criteria prioritisation and scenario caveats."
agent: "agent"
---

# Stage 15: Cooling Intervention Screening

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md`, `docs/measurement-spec.md`, `docs/data-model.md`, `docs/governance-security.md`, Stage 11–14 outputs

**Prerequisites:** Stages 01–14 `complete` or explicitly waived. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** per-unit (and, where data allows, per-site) intervention **screening priorities** combining need (hazard, exposure, vulnerability) with feasibility, plus clearly caveated scenario estimates.

**Non-goals:** engineering design, species selection, cost-benefit analysis, guaranteed temperature reductions, building-level prescriptions.

## 2. Domain-learning Objective

Explain: how tree canopy cools (shade, evapotranspiration) and its water demand in arid climates; cool roofs (albedo increase) and their effect on roof surface vs street-level air temperature; other options (shade structures, cool pavements, water features); why literature effect sizes transfer imperfectly across climates; multi-criteria decision analysis (MCDA) and its weighting sensitivity; why model-based what-if (Stage 14) is associational.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Intervention types in scope:** tree cover, cool roofs, plus any others.
2. **Feasibility layers:** e.g. available pervious open space excluding roads/water; roof area from building footprints with flat-roof assumption; exclusions (airports, industrial, protected areas); data gaps declared.
3. **Prioritisation method:** need × feasibility MCDA with versioned weights (recommended) vs rule-based tiers vs Pareto ranking.
4. **Scenario estimates:** none; literature-range estimates with citations; or Stage 14 model what-if with associational caveats — or both, clearly separated.

## 4. Evidence Plan

Research and cite effect-size ranges for relevant climates with access dates; compute priorities on the approved scope and run weight-sensitivity before asking for acceptance.

## 5. Approval Gate

Approve types, feasibility rules, method and scenario approach before implementing; accept the product after review.

## 6. Work Steps

1. Methodology in `docs/methodology/intervention-screening.md` (inputs, rules, weights, cited effect ranges, cannot-claim).
2. Reusable functions for feasibility masks/areas, priority scoring and scenario estimates (with ranges, not points).
3. Gold tables per Stage 06: candidate units/sites, feasible areas, need score, feasibility score, priority, scenario range, assumptions version.
4. Tests: exclusions respected, no negative feasible area, weights versioned, ranges ordered. Run immediately.
5. `docs/evaluation/intervention-screening.md` with sensitivity and limitations.
6. ADRs; traceability.

## 7. Deliverables

- Methodology, code, tests, gold tables, evaluation report, ADRs, project-state update.

## 8. Acceptance Checks

- Every priority traces to need and feasibility inputs and a weights/assumptions version.
- Scenario values are ranges with citations or model references.
- Cannot-claim statements present in docs and output metadata.

**What falsifies success:** a single-number "°C reduction" without range or source; recommendations presented as designs.

## 9. Failure and Blocker Handling

If feasibility data is missing for an intervention type, downgrade it to need-only screening or defer it; the user decides.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(interventions): add cooling intervention screening and prioritisation`
- Next prompt: `16-airflow-orchestration-and-recovery.prompt.md`. Do not run it automatically.
