---
description: "Stage 07: Agree threat model, data classification, licensing and attribution, ethics of vulnerability labelling, Power BI publication rules, retention, lineage and credential lifecycle, as implementable controls."
agent: "agent"
---

# Stage 07: Governance, Ethics and Security Design

## Required Context

- [Shared workflow contract](../instructions/heat-workflow.instructions.md)
- [Project state](../../docs/project-state.md)
- [Decision index](../../docs/decisions/README.md)
- `docs/requirements.md`, `docs/source-register.md`, `docs/architecture.md`, `docs/data-model.md`

**Prerequisites:** Stages 01–06 `complete`. Otherwise stop.

## 1. Objective, Boundaries and Non-goals

**Objective:** implementable controls with acceptance checks, not policy prose, covering security, licensing, ethics and governance.

**Non-goals:** implementing scans or controls (Stages 08–21 build them; Stage 21 verifies).

## 2. Domain-learning Objective

Explain: licence families (Copernicus terms, CC BY 4.0, ODbL share-alike for OSM-derived databases, USGS public domain, NASA data policy, ECMWF/CDS licence) and how they affect publishing derived products; why vulnerability maps can stigmatise communities or reveal sensitive populations (e.g. worker accommodation); responsible-AI concerns for risk models (bias from modelled population inputs, uneven data quality across neighbourhoods); and Power BI exposure risks (Publish to web is public; `.pbix` files embed data).

## 3. Decision Checkpoints

Ask at most 2–4 related questions per interaction and wait.

1. **Exposure model:** local-only services bound to `127.0.0.1` (recommended) vs LAN vs public demo.
2. **Data classification and publication:** which layers are public (e.g. LST composites), restricted (e.g. vulnerability scores at fine units) or never published; minimum aggregation size; whether sensitive indicators are shown as classes rather than values.
3. **Power BI publication rule:** Desktop-only with screenshots in the repo (recommended), a `.pbip` project committed without data, or Service publishing (requires licensing; Publish to web forbidden for restricted layers).
4. **Credential lifecycle and retention:** where Earthdata/CDS/other keys live, rotation, and retention/deletion of bronze data and model artefacts.

## 4. Evidence Plan

Verify licence texts and any Power BI publication/licensing facts with official sources and access dates.

## 5. Approval Gate

Present the control list with checks; write after approval.

## 6. Work Steps

1. Write `docs/governance-security.md`: threat model (assets, actors, trust boundaries), data classification, licence and attribution matrix, ethics and responsible-use statement, publication rules (incl. Power BI), access roles, credential lifecycle, retention and deletion, lineage and reproducibility rules, dependency policy.
2. For each control: owner stage and an executable or reviewable acceptance check.
3. Record ADRs.

## 7. Deliverables

- `docs/governance-security.md`, ADRs, project-state update.

## 8. Acceptance Checks

- Every control has an owner stage and a check.
- Every source has an attribution requirement recorded.
- An explicit rule exists for publishing vulnerability outputs and Power BI artefacts.

**What falsifies success:** an ethics statement with no enforceable rule; OSM-derived tables published without ODbL consideration.

## 9. Failure and Blocker Handling

If a licence is unclear, mark the source restricted until verified.

## 10. State, Completion Report and Handoff

- Suggested commit subject (propose only): `docs: add governance, ethics and security design`
- Next prompt: `08-repository-and-local-infrastructure.prompt.md`. Do not run it automatically.
