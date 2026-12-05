# 0007. Uncertainty communication

- Status: accepted
- Date: 2026-12-05
- Stage: 02-domain-and-measurement
- Affected stages: 06, 10, 12, 13, 15, 17, 18, 19

## Question

How are coverage and uncertainty (requirement A4, BQ5) represented and communicated to the analyst (P1) and the decision-maker (P2)?

## Options considered

1. **Layered:** valid-observation count and valid-pixel share, inter-scene variability, `ST_QA` retrieval uncertainty and rank-range sensitivity, plus a three-level confidence class derived from them.
2. **Quantitative metrics only**, no confidence classes. Complete, but hard for decision-makers to read.
3. **Confidence classes only.** Simplest, but hides the reasons behind them.
4. Custom.

## User selection

Option 1: **layered metrics plus a derived three-level confidence class.**

## Rationale

The analyst needs the metrics to audit results. The decision-maker needs a readable summary. Deriving classes from published metrics keeps them traceable.

## Evidence

- Verified: Landsat C2 `ST_QA` gives per-pixel ST uncertainty in Kelvin (USGS QA bands page, accessed 2026-12-05).
- Proposed: field list in [measurement-spec.md](../measurement-spec.md) §4.

## Consequences

- Data contracts (Stage 06) include the §4 fields. Power BI (Stage 19) shows confidence alongside rankings.
- Confidence-class rules are proposed targets for Stages 12–13 and must not be shown as validated.
- A class is never shown without its underlying fields being available in the extract or report.
