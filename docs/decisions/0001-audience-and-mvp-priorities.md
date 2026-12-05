# 0001. Audience and MVP priorities

- Status: accepted
- Date: 2026-12-05
- Stage: 01-business-requirements
- Affected stages: 02–22 (in particular 03, 04, 07, 12, 13, 14, 15, 19)

## Question

Who is the platform's primary audience, and which capabilities make up the MVP? These choices set the ethics and publication constraints, the data requirements and the delivery scope for every later stage.

## Options considered

Audience:
1. Urban-planning analyst preparing prioritisation evidence for an authority. Fits a planning time scale and Power BI Desktop, and keeps sensitive layers in an analyst context.
2. Public-facing heat map for residents. Much stricter ethics and publication constraints (stigmatisation risk, licences, LST misread as felt temperature). Power BI Desktop is not a public channel.
3. Engineering portfolio showcase with an analyst narrative. Lightest technically, but weaker as decision support.
4. Custom.

MVP set (capabilities: 1 hotspot mapping, 2 exposure/vulnerability scoring, 3 heat-risk ML, 4 intervention screening, 5 multi-year trends):
1. (1) + (2) + first-cut (4); (3) as the next increment; (5) later. Recommended.
2. Leaner: (1) + (2) only.
3. Broader: (1) + (2) + (3) + first-cut (4).
4. Custom ranking.

## User selection

Audience: option 1, **urban-planning analyst for an authority**. MVP: the **recommended set**: hotspot mapping (1), exposure and vulnerability scoring (2) and a first cut of cooling-intervention screening (4) in the MVP; heat-risk ML (3) as Increment 1; multi-year trends (5) later.

## Rationale

The analyst framing matches long-term planning decisions and the selected BI tool, and it keeps the publication risk manageable. The MVP covers the full hazard → exposure/vulnerability → intervention chain without making ML a prerequisite for a useful result.

## Evidence

- Assumption: neighbourhood-scale demographic data and building/roof footprints may not be openly available for the UAE. WorldPop's 100 m UAE grids were listed during pre-project desk research (2026-12-05) but not yet verified for use. Stage 03 verifies.

## Consequences

- If neighbourhood data is unavailable, capability (2) uses a labelled fallback (modelled population grids and/or H3 cells). The MVP must not silently assume that neighbourhood data exists.
- Capability (4) depends on building/roof and land-cover data that Stage 03 still has to verify.
- A public-facing product and Power BI Service publishing are out of the MVP. Adding them later requires a new decision and a Stage 07 review.
