# 0003. Acceptance frameworks, decision outputs and non-goals

- Status: accepted
- Date: 2026-12-05
- Stage: 01-business-requirements
- Affected stages: 05, 06, 07, 09, 10, 12–22

## Question

What does the authority analyst receive, how is success measured, and what is explicitly out of scope?

## Options considered

Decision outputs (multi-select): ranked list of spatial units; hazard/exposure/vulnerability/risk maps; Power BI Desktop report; methodology and limitations note; intervention screening shortlist with ranges; downloadable data extract.

Acceptance framework: two separate families were proposed.
1. Separate reliability (R1–R5) and analytical (A1–A6) criteria, each with verification evidence and an owning stage. Recommended.
2. Custom amendments.

Non-goals: the proposed list in [requirements §7](../requirements.md#7-non-goals), open to amendment.

## User selection

All six decision outputs were selected, **including the downloadable data extract**. The requirements outline, with the reliability and analytical criteria and the non-goals, was **approved without amendments**.

## Rationale

Keeping reliability and analytical validity separate prevents a well-engineered pipeline from being mistaken for a valid product, and the reverse. The non-goals enforce the heat-domain honesty rules (LST is not air temperature, no causal or health claims, screening rather than design).

## Evidence

- All criteria are **proposed targets**; none is achieved. Numeric thresholds are deferred to their owning stages (e.g. Stage 12 for the hotspot agreement metric).

## Consequences

- See [requirements §8](../requirements.md#8-acceptance-criteria) for criteria R1–R5 and A1–A6 and their owning stages.
- Distribution of the data extract is subject to the Stage 07 licence and sensitivity rules.
- A public-facing map, Power BI Service publishing, real-time alerting, health prediction and causal attribution stay out of scope unless a new ADR changes this.
