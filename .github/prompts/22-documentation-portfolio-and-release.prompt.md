---
description: "Stage 22: Polish documentation and the portfolio story from implemented reality, run a publication-readiness review, choose a code licence, and hand over with release notes and a backlog."
agent: "agent"
---

# Stage 22: Documentation, Portfolio and Release

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- All approved documents, `docs/verification-report.md`, evaluation reports and model card

**Prerequisites:** Stages 01–21 `complete` or explicitly waived. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** accurate, verified documentation and a truthful portfolio narrative; a publication-readiness review; release handover.

**Non-goals:** invented achievements; publishing restricted data; Git/remote operations without explicit request.

## 2. Domain-learning Objective

Explain how to communicate heat-risk results to planners responsibly: what the maps mean, what they cannot claim, and how uncertainty should change decisions. Explain why the code licence is independent of source-data licences and how to state both.

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Code licence** (e.g. MIT, Apache-2.0), separate from data terms.
2. **Portfolio narrative emphasis:** engineering platform, heat-risk analytics, or decision-support/BI.
3. **Published artefacts:** screenshots, demo data, Power BI project without data, sample STAC catalogue.
4. **Release operations:** which Git/GitHub operations the user explicitly wants performed vs manual steps.

## 4. Evidence Plan

Check every command, link, attribution and architecture-to-code statement against the repository.

## 5. Approval Gate

Approve the documentation plan and each release operation separately.

## 6. Work Steps

1. Root `README.md`: problem, users, what it does and does not do, architecture diagram, quickstart, measured results, limitations, attribution.
2. Guides: developer guide, data dictionary, methodology index, Power BI user guide, runbooks, ADR index.
3. Portfolio story: business value for urban planners, senior engineering trade-offs, what was deferred and why.
4. Publication-readiness review: secrets, data/dependency licences, large files, reproducibility, CI, docs.
5. Release notes, repository metadata proposal, final requirement/evidence checklist and prioritised backlog (e.g. night-time LST, station-based validation, additional cities, health-data partnerships).
6. Review commit history without rewriting it.

## 7. Deliverables

- README, guides, portfolio narrative, readiness report, licence file (after approval), release notes, backlog, project-state final update.

## 8. Acceptance Checks

- All commands and links verified.
- Every claim traces to evidence; limitations and cannot-claim statements are visible.
- Attribution for every source present.

**What falsifies success:** a README claiming validated accuracy or health impact without evidence.

## 9. Failure and Blocker Handling

If tooling or auth for GitHub is unavailable, provide manual steps instead.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `docs: finalise documentation, portfolio story and release checklist`
- This is the final stage. Report remaining backlog and stop.
