# 0002. Cadence and heat-wave scope

- Status: accepted
- Date: 2026-12-05
- Stage: 01-business-requirements
- Affected stages: 02, 03, 04, 05, 10, 12, 16, 20

## Question

How often should the platform produce an assessment, and is heat-wave event analysis in scope? Cadence drives the compositing design, compute and storage budgets and orchestration schedules.

## Options considered

Cadence:
1. Annual summer-season assessment (multi-scene composite, refreshed yearly). Matches planning decisions, keeps laptop compute small, and extends naturally to multi-year trends. Recommended.
2. Seasonal. Shows seasonal contrast at roughly 2–4× the processing.
3. Monthly. Highest processing; more cloud/haze gaps per composite; little planning value.
4. Custom.

Heat-wave event analysis:
1. Deferred as a later increment. Recommended.
2. In MVP as a single retrospective case study.
3. Explicit non-goal.

## User selection

Cadence: **annual summer-season assessment**. Heat-wave event analysis: **deferred as a later increment**.

## Rationale

Planning decisions use robust seasonal aggregates, not single dates. One composite per year keeps the pipeline laptop-sized. Event analysis needs separate thresholds and coarse air-temperature data (e.g. ERA5-Land, ≈9 km), so it is better added once the core is working.

## Evidence

- Assumption: summer haze and dust reduce the number of usable LST scenes in the UAE, which favours multi-scene composites. Stage 03 measures this.

## Consequences

- Stages 02 and 04 must fix the exact summer window and compositing rules.
- Orchestration (Stage 16) is scheduled annually, with on-demand reruns for backfill.
- Multi-year trends (capability 5) build on the annual composites.
- Heat-wave event analysis needs its own decision when it is picked up.
