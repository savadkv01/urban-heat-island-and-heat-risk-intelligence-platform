# Architecture and Project Decision Records

This folder holds numbered decision records (ADRs) for material project decisions. Record a decision only after the user selects an option. The agent never fills in a user's answer.

## Conventions

- File name: `NNNN-short-kebab-title.md`, numbered sequentially from `0001`.
- Status: `proposed`, `accepted`, `superseded by NNNN` or `rejected`.
- To change an accepted decision, create a new ADR that supersedes it, set the old ADR's status to `superseded by NNNN`, leave its content unchanged, and record invalidated downstream approvals in [project state](../project-state.md).

## Index

| ADR | Title | Status | Stage | Date |
| --- | --- | --- | --- | --- |
| [0001](0001-audience-and-mvp-priorities.md) | Audience and MVP priorities | accepted | 01 | 2026-12-05 |
| [0002](0002-cadence-and-heat-wave-scope.md) | Cadence and heat-wave scope | accepted | 01 | 2026-12-05 |
| [0003](0003-acceptance-frameworks-and-non-goals.md) | Acceptance frameworks, decision outputs and non-goals | accepted | 01 | 2026-12-05 |
| [0004](0004-hazard-indicator-family.md) | Hazard indicator family | accepted | 02 | 2026-12-05 |
| [0005](0005-composite-and-extreme-semantics.md) | Composite and "extreme" semantics | accepted | 02 | 2026-12-05 |
| [0006](0006-vulnerability-framework.md) | Vulnerability framework | accepted | 02 | 2026-12-05 |
| [0007](0007-uncertainty-communication.md) | Uncertainty communication | accepted | 02 | 2026-12-05 |

## Template

```markdown
# NNNN. <Decision title>

- Status: proposed | accepted | superseded by NNNN | rejected
- Date: YYYY-MM-DD
- Stage: NN-<stage-name>
- Affected stages: <list>

## Question
<The decision the user was asked to make, and why it was material.>

## Options considered
1. <Option A>: trade-offs, laptop/resource impact, delivery impact
2. <Option B>: ...
3. <Custom / other>: ...

## User selection
<The user's exact selection, quoted or faithfully paraphrased, including any custom details.>

## Rationale
<Why this option was chosen.>

## Evidence
<Links to source documentation (with access dates), measurements, probe outputs and commands. Label each item as verified, measured or assumption.>

## Consequences
<What this enables or constrains, follow-up work, risks, ethical considerations and residual uncertainty.>
```
