---
description: "Stage 19: Build the Power BI Desktop decision-support report on the approved star schema: semantic model, DAX measures, map visuals, uncertainty display, refresh, source control and publication rules."
agent: "agent"
---

# Stage 19: Power BI Analytics and Reporting

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md` (decision outputs), `docs/data-model.md` (star schema), `docs/governance-security.md` (Power BI publication rules), `docs/architecture.md`, Stage 18 serving views/exports

**Prerequisites:** Stages 01–18 `complete` or explicitly waived. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** a Power BI Desktop report that lets an authority analyst prioritise cooling action: where it is hottest, who is exposed and vulnerable, what interventions are feasible, and how confident the evidence is.

**Non-goals:** recomputing analytics in DAX or Power Query (logic stays in the package); publishing to Power BI Service unless approved; rendering full-resolution rasters inside Power BI.

## 2. Domain-learning Objective

Explain: semantic models and star schemas in Power BI; Import vs DirectQuery trade-offs on a laptop; DAX measures vs calculated columns; spatial visual options and their limits and data-egress implications; designing for uncertainty (coverage, confidence classes, sensitivity ranges) so users don't over-read rankings; accessible colour choices for heat maps.

The agent cannot operate Power BI Desktop directly unless a suitable tool is available and approved. Provide exact, step-by-step instructions and text-based artefacts (e.g. Power BI Project `.pbip` files, DAX/M snippets, theme JSON), and ask the user to perform and confirm GUI steps.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Connection mode:** Import from PostGIS views or Parquet exports (recommended for laptop) vs DirectQuery.
2. **Map visual:** built-in map/filled map, Shape map with TopoJSON of spatial units, Azure Maps visual, ArcGIS for Power BI, or a certified custom visual — verify current availability, account requirements and whether data leaves the machine before recommending; respect Stage 07 rules.
3. **Report pages:** e.g. Overview, Heat hotspots, Vulnerability, Intervention priorities, Evidence & uncertainty, Methodology & attribution; drill-through from unit to details; link-out to the Stage 18 map view for rasters.
4. **Source control format and publication:** `.pbip` project (text-based, reviewable) without embedded restricted data vs `.pbix` kept untracked; screenshots for the portfolio; Service publication only if approved.

## 4. Evidence Plan

Verify Power BI features and formats against current Microsoft documentation with access dates. After building, measure refresh time and file size on the laptop.

## 5. Approval Gate

Approve connection, visuals, page plan and publication approach before building.

## 6. Work Steps

1. Semantic model from the Stage 06 star schema; relationships, hierarchies (unit → district), and a documented measure list (e.g. mean LST anomaly, % units in significant hotspots, population exposed in hotspots, vulnerability class counts, feasible canopy area, priority rank).
2. DAX measures in a reviewable form; no secrets in connection strings (use Windows credential prompts or parameters).
3. Pages with legends, units, coverage and uncertainty indicators; `insufficient_evidence` shown explicitly; cannot-claim text on the methodology page; attribution notices.
4. Accessibility checks (colour-blind-safe palettes, alt text, keyboard order).
5. Refresh runbook `docs/runbooks/power-bi.md` (connection, refresh, troubleshooting) and `docs/bi/report-guide.md` for users.
6. Data-free `.pbip` (or approved alternative) and screenshots added per Stage 07 rules.

## 7. Deliverables

- Power BI project artefacts, measure catalogue, theme, runbook, user guide, screenshots, ADRs, project-state update.

## 8. Acceptance Checks

- Report totals reconcile with gold tables (e.g. population exposed, unit counts) within stated tolerance — check with a script against the serving views.
- Every map/visual shows units, legend and coverage/uncertainty context.
- No credentials or restricted data in committed artefacts (scan).
- User confirms the report opens and refreshes on their machine.

**What falsifies success:** business logic re-implemented in DAX that diverges from gold; rankings shown without uncertainty; a `.pbix` with restricted data committed.

## 9. Failure and Blocker Handling

If a map visual is unavailable or requires an account the user won't create, fall back to Shape map or a static map image plus link-out; the user decides.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `feat(bi): add Power BI decision-support report project and guides`
- Next prompt: `20-observability-performance-and-finops.prompt.md`. Do not run it automatically.
