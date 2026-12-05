# Business Requirements

- Stage: 01-business-requirements
- Status: approved by the user on 2026-12-05
- Decisions: [ADR 0001](decisions/0001-audience-and-mvp-priorities.md), [ADR 0002](decisions/0002-cadence-and-heat-wave-scope.md), [ADR 0003](decisions/0003-acceptance-frameworks-and-non-goals.md)

> All numeric or qualitative targets in this document are **proposed targets**. None is achieved yet. Statements about data availability are **assumptions** until Stages 03–04 verify them.

## 1. Context

The platform is a **planning-oriented decision-support** tool. It screens urban heat hazard, population exposure and vulnerability, and helps an authority's analysts prioritise cooling interventions such as tree cover and cool roofs. Every output is a **screening signal**, not an engineering design, a health prediction or a validated causal effect.

The analysis follows the IPCC-style framing **risk = hazard × exposure × vulnerability**:

| Component | Meaning here | Primary capability |
| --- | --- | --- |
| Hazard | Surface heat (land-surface temperature, LST) hotspots | Hotspot mapping |
| Exposure | People (modelled population) present in hot areas | Exposure scoring |
| Vulnerability | Sensitivity (e.g. age structure) and adaptive capacity (e.g. green space) | Vulnerability scoring |

Geography is **not yet decided**. The UAE is preferred if suitable open data exists at a useful neighbourhood scale; Stage 04 decides on evidence. This is a public portfolio project and claims no endorsement by any authority.

## 2. Personas

| ID | Persona | Role | Needs |
| --- | --- | --- | --- |
| P1 | Planning analyst (primary) | Prepares prioritisation evidence for an urban authority | Ranked spatial units, maps, Power BI Desktop report, data extract, methodology note |
| P2 | Decision-maker (secondary, served through P1) | Approves cooling programmes and budgets | Concise ranked shortlist, plain-language caveats, uncertainty |
| P3 | Platform engineer / maintainer | Runs and maintains the annual refresh | Reproducible, recoverable pipeline; lineage and run evidence |

## 3. Decision Workflow

1. Build an annual summer-season LST composite for the area of interest.
2. Derive hazard products: LST anomalies and hotspots.
3. Score exposure and vulnerability per spatial unit.
4. Combine them into a heat-risk ranking, with a sensitivity analysis.
5. Screen cooling-intervention candidates (tree cover, cool roofs) and give indicative effect ranges.
6. P1 reviews the results in Power BI Desktop and inspects maps and coverage.
7. P1 hands P2 the ranked shortlist, the methodology and limitations note, and the data extract.

The time scale is **long-term planning**. Operational heat-wave response is out of scope (see non-goals).

## 4. Business Questions

| ID | Question |
| --- | --- |
| BQ1 | Where are the persistent summer surface-heat hotspots, and how strong are they relative to a defined reference? Day/night availability is decided in Stage 02. |
| BQ2 | How many people (modelled population) live in or near those hotspots? |
| BQ3 | Which spatial units combine high hazard, exposure and vulnerability, and how stable is their ranking under alternative weighting, normalisation and spatial-unit choices? |
| BQ4 | Where do low tree cover and roof or surface characteristics indicate candidates for tree planting or cool roofs, with indicative (transferred) effect ranges? |
| BQ5 | How certain is each output, and what data coverage supports it? |

## 5. Capability Priority and MVP

| Rank | Capability | Scope | Notes |
| --- | --- | --- | --- |
| 1 | Heat hotspot mapping (LST-based hazard) | **MVP** | Annual summer composite |
| 2 | Exposure and vulnerability scoring by neighbourhood | **MVP** | Depends on neighbourhood-scale data (assumption, unverified). Fallback: modelled population grids and/or H3 cells, labelled as modelled |
| 4 | Cooling intervention screening (tree cover, cool roofs) | **MVP, first cut** | Screening priorities with transferred literature effect ranges. Building/roof data availability is unverified |
| 3 | Heat-risk modelling (ML) | **Increment 1** (after MVP) | Spatial block cross-validation against a simple baseline |
| 5 | Multi-year heat trend indicators | **Later increment** | Follows naturally from the annual cadence |
| — | Heat-wave event analysis | **Later increment** | Deferred (ADR 0002) |

**Cadence:** an annual summer-season assessment. Stages 02 and 04 fix the exact months and the compositing rules.

### MVP decision outputs

- A ranked list of spatial units (neighbourhoods or a labelled fallback unit) by heat risk.
- Hazard, exposure, vulnerability and risk maps.
- A Power BI Desktop report (analyst dashboard).
- A methodology and limitations note.
- An intervention screening shortlist (tree cover and cool roofs) with indicative ranges.
- A downloadable data extract (tables, GeoParquet, COG). Distribution is subject to the licence and sensitivity rules set in Stage 07.

## 6. Later Increments

- Increment 1: heat-risk ML modelling (capability 3).
- Multi-year trend indicators (capability 5).
- Heat-wave event analysis, e.g. a retrospective case study.
- Any public-facing product or Power BI Service publishing. This would need a separate decision plus Stage 07 review.

## 7. Non-goals

- No health-outcome, mortality or morbidity prediction without approved health data.
- No building-level engineering prescriptions, designs or cost-benefit analyses.
- No causal attribution (e.g. "low tree cover causes hotspots") unless a later stage designs a causal method and the user approves it.
- No real-time alerting or operational heat-wave response.
- No claim that LST equals air temperature or human heat stress.
- No claim of endorsement by, or knowledge of the internal systems of, any authority or employer.
- No paid data, paid cloud services or GPU requirement.
- No public-facing resident heat map and no Power BI Service publishing in the MVP.

## 8. Acceptance Criteria

Reliability and analytical criteria are kept separate on purpose: a reliable pipeline can still produce a misleading product, and an analytically valid product can still be produced by a fragile pipeline. All entries are **proposed targets**.

### 8.1 Reliability

| ID | Criterion | Verification evidence | Owning stage(s) |
| --- | --- | --- | --- |
| R1 | Rerunning the same period and configuration produces no duplicate published products, table rows or STAC items | Rerun test with before/after catalogue and table counts | 09, 16, 18 |
| R2 | A failed task recovers on retry without manual data repair | Injected-failure test and orchestration log | 16, 21 |
| R3 | Every published product carries lineage: source scene IDs, configuration version, code version | Automated lineage check on published metadata | 06, 21 |
| R4 | Invalid or out-of-contract inputs are quarantined, not published | Bad-input fixture test | 17 |
| R5 | The annual refresh runs within an approved laptop resource budget, and a refresh deadline is defined | Resource and run-time report. Budget set in Stage 05, deadline defined later | 05, 20 |

### 8.2 Analytical

| ID | Criterion | Verification evidence | Owning stage(s) |
| --- | --- | --- | --- |
| A1 | Hotspot products agree with independent reference evidence (alternative sensor and/or station data) by a metric and threshold decided in Stage 12 | Hotspot evaluation report | 12 |
| A2 | Vulnerability and risk rankings report their sensitivity to weighting, normalisation and spatial unit (MAUP) | Sensitivity report, e.g. rank-stability statistics | 13 |
| A3 | The heat-risk ML model beats a stated simple baseline under spatial block cross-validation, with recorded seeds | Model card and cross-validation results | 14 |
| A4 | Every output reports its coverage (e.g. valid-pixel share, scene count) and uncertainty | Product metadata fields and report review | 10, 12, 13, 14, 15 |
| A5 | Intervention outputs cite their transferred effect-size sources and present ranges, not guaranteed reductions | Screening report review | 15 |
| A6 | Labels, the report and the methodology note follow the heat-domain honesty rules: LST is not air temperature, resolution is stated, no ecological fallacy, sensitive layers are handled carefully | Document and report review | 07, 19, 22 |

## 9. Assumptions and Open Questions

| Item | Type | To resolve in |
| --- | --- | --- |
| Neighbourhood boundaries and demographic variables are openly available for the UAE | Assumption (unverified) | 03, 04 |
| Building or roof footprints suitable for cool-roof screening are openly available | Assumption (unverified) | 03, 04 |
| Day vs night LST availability and quality during summer haze and dust | Open question. Stage 02 chose day primary + conditional night (ADR 0004); coverage to measure | 03 |
| Exact summer-season window and compositing rules | Compositing rule decided: per-pixel median (ADR 0005). Months open | 04 |
| Independent reference evidence for A1 (stations, alternative sensor) | Open question | 03, 12 |
| Spatial unit: administrative neighbourhood vs H3 or grid fallback | Open question | 04 |
| Laptop resource budget and refresh deadline | Open question | 05, 20 |
| Redistribution terms for the data extract | Open question | 07 |

## 10. Requirement-to-Stage Traceability

| Requirement | Stages |
| --- | --- |
| BQ1 Hotspots | 02, 03, 04, 09, 10, 11, 12 |
| BQ2 Exposure | 03, 04, 11, 13 |
| BQ3 Risk ranking and stability | 06, 13, 14 (increment) |
| BQ4 Intervention screening | 03, 15 |
| BQ5 Coverage and uncertainty | 10, 12, 13, 15, 17 |
| Outputs: ranked list, maps | 12, 13, 15, 18 |
| Output: Power BI Desktop report | 06, 19 |
| Output: methodology note | 02, 19, 22 |
| Output: data extract | 06, 07, 18 |
| R1–R5 | 05, 06, 09, 16, 17, 18, 20, 21 |
| A1–A6 | 07, 10, 12, 13, 14, 15, 19, 22 |
| Non-goals | 07, 22 |

### Measurement traceability (Stage 02)

Indicator definitions live in [measurement-spec.md](measurement-spec.md) (ADRs [0004](decisions/0004-hazard-indicator-family.md)–[0007](decisions/0007-uncertainty-communication.md)).

| Requirement | Measurement-spec indicators |
| --- | --- |
| BQ1 Hotspots | H1 day intra-urban anomaly (primary), H2 night anomaly (conditional), H3 hotspot classification |
| BQ2 Exposure | E1 population exposure |
| BQ3 Risk ranking and stability | V1 vulnerability index, R1 risk composite, rank-range sensitivity |
| BQ4 Intervention screening | I1 cooling-intervention screening |
| BQ5 Coverage and uncertainty | §4 uncertainty and coverage fields, confidence class |
| A4 | §4 fields on every product |
| A6 | Cross-cutting rules C2, C3, C13 and §5 cannot-claim statements |
| Deferred capabilities | M1 ML, T1 trends, W1 heat-wave events (provisional) |
