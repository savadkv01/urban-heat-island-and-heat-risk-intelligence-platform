# Measurement Specification

- Stage: 02-domain-and-measurement
- Status: approved plan, written 2026-12-05
- Decisions: [ADR 0004](decisions/0004-hazard-indicator-family.md), [ADR 0005](decisions/0005-composite-and-extreme-semantics.md), [ADR 0006](decisions/0006-vulnerability-framework.md), [ADR 0007](decisions/0007-uncertainty-communication.md)
- Vocabulary and source keys (S1…): [domain-glossary.md](domain-glossary.md)

> This document defines **what** each indicator measures and what it **cannot claim**. It does not choose sources (Stage 03), the geography, AOI or spatial unit (Stage 04), or algorithms, parameters and thresholds (Stages 12–15). Every numeric value below is a **proposed target** or a cited fact. **No threshold here is validated.**

## 1. Cross-cutting Rules

| # | Rule |
| --- | --- |
| C1 | **Units.** Store LST in Kelvin (`K`) and display in °C with a "surface temperature (LST)" label. Anomalies are in K (equal to °C differences) or unitless z-scores. Population in persons. Indices are unitless, with the normalisation method recorded. |
| C2 | **Labelling.** Every LST-derived product is labelled *land-surface (skin) temperature at satellite overpass time*, with the overpass local-time window. Never "air temperature", "felt temperature" or "heat stress". |
| C3 | **Resolution honesty.** Products state the native resolution and the product grid. Landsat ST: 100 m native, 30 m grid (S3). ECOSTRESS: 70 m (S5). Reanalysis: ≈9 km or 0.5° × 0.625° (S9, S10). Reanalysis values are never shown as neighbourhood information. |
| C4 | **Time of day.** Day and night products are never pooled into one composite. Day = Landsat ≈10:00 local (S4). Night = ECOSTRESS acquisitions in a night window, defined in Stage 03/04 from the observed times (S6). |
| C5 | **Season window.** One annual summer window (ADR 0002). The exact months are fixed in Stage 04. The same window is used every year for comparability. |
| C6 | **Composite.** The per-pixel **median** of valid observations (ADR 0005). Also store `n_valid`, IQR and the median `ST_QA`. |
| C7 | **Masks.** Applied before compositing: fill; cloud, cloud shadow and dilated cloud (Landsat `QA_PIXEL`, S2); per-pixel uncertainty limit (`ST_QA`, S2; limit P, Stage 10); ECOSTRESS cloud/QC layers (Stage 03 to profile); water bodies (from a land-cover source, Stage 03). |
| C8 | **Reference frame.** The hazard is **intra-urban**: anomalies are computed against the distribution of urban pixels in the same AOI, season and time of day. Urban-minus-desert SUHI is reported only as context, never as the hazard (ADR 0004; S11, S12). |
| C9 | **Comparability.** Absolute LST is comparable across years only for the same sensor family, time of day and window. Anomalies and ranks are the comparable quantities. Cross-sensor comparison (Landsat vs ECOSTRESS) is evidence for criterion A1, not a merged product. |
| C10 | **Aggregation.** Pixel-to-unit aggregation reports the median and the valid-pixel share. Population-weighted statistics are stored separately from area-weighted ones. The method is recorded in metadata. |
| C11 | **Uncertainty.** Every product carries the layered uncertainty fields in §4 (ADR 0007). |
| C12 | **Lineage.** Every product records source scene IDs, configuration version and code version (requirements R3). |
| C13 | **Modelled inputs.** Modelled inputs (WorldPop, reanalysis) are labelled *modelled* in metadata, the report and the legend. |
| C14 | **Sensitive layers.** Vulnerability and risk outputs follow the Stage 07 publication rules. Until those exist they are analyst-only. |

## 2. MVP Indicators

### H1. Daytime intra-urban LST anomaly (primary hazard)

| Field | Specification |
| --- | --- |
| Capability / question | Hotspot mapping. BQ1 |
| Quantity | **Physical, derived:** deviation of the summer median daytime LST from the AOI urban distribution |
| Candidate inputs | Landsat 8/9 C2 L2 ST + `ST_QA` + `QA_PIXEL` (S1, S2). Urban mask from a land-cover or settlement source (candidates: ESA WorldCover, GHSL; Stage 03) |
| Formula family | `LST_med(p) = median_t{ST(p,t) : valid}`. `ΔLST(p) = LST_med(p) − median_{u∈urban} LST_med(u)` (K). Also `z(p)` or an intra-urban percentile rank. Exact robust-scale choice (e.g. MAD vs SD): Stage 12 |
| Unit | K (anomaly). Unitless (z or percentile) |
| Grain | 30 m product grid (100 m native) → aggregated to the Stage 04 spatial unit |
| Comparability | Within an AOI-season-year. Across years only as anomalies or ranks (C9) |
| Masks | C7, plus the non-urban mask for the reference distribution. Water excluded |
| Confounders | Overpass at ≈10:00 underrepresents afternoon peak and night heat (S4, S12). Quartz-sand emissivity in bare plots (S17). Construction sites. Tower shadows. Irrigation cooling. Dust/haze bias up to about −3 K (S13). Residual cloud (cold bias) |
| Uncertainty | `n_valid`, IQR, median `ST_QA`, valid-pixel share per unit, confidence class (§4) |
| Cannot claim | LST ≠ air temperature, and LST ≠ human heat stress. Not "the temperature people feel". Not the afternoon maximum or night conditions. Not a health impact. Hot-vs-desert comparisons do not show the city is "cool" for people |

### H2. Night-time intra-urban LST anomaly (supplementary, conditional)

| Field | Specification |
| --- | --- |
| Capability / question | Hotspot mapping (supplementary layer). BQ1 |
| Status | **Conditional** (ADR 0004). Kept only if Stage 03 shows enough clear night scenes per summer. The minimum is a proposed target set in Stage 03/12. If not, it is reported as unavailable, not silently dropped |
| Quantity | Physical, derived: deviation of summer median night LST from the AOI urban night distribution |
| Candidate inputs | ECOSTRESS ECO_L2T_LSTE v002 (70 m) with QC/cloud layers (S5). MODIS night LST (1 km, S7) as coarse context or cross-check only |
| Formula family | Same as H1, on night acquisitions only (C4) |
| Unit | K, or unitless |
| Grain | 70 m tile grid → spatial unit |
| Comparability | Not comparable in absolute terms with H1 (different time, sensor and algorithm). Compare **ranks** or **spatial patterns** only |
| Masks | ECOSTRESS QC and cloud mask, water. Night-window filter on acquisition time |
| Confounders | Irregular ISS sampling (variable hour within the night window) (S6). Fewer scenes. Anthropogenic heat. Coastal humidity |
| Uncertainty | As H1, plus the spread of acquisition times |
| Cannot claim | As H1. In addition, a night LST value does not represent indoor temperature or sleep conditions |

### H3. Hotspot classification

| Field | Specification |
| --- | --- |
| Capability / question | Hotspot mapping. BQ1 |
| Quantity | **Constructed:** statistically significant spatial clusters of high H1 (and separately H2) |
| Candidate inputs | H1/H2 at pixel or unit grain |
| Formula family | Getis-Ord Gi\* z-scores (S21) with Benjamini–Hochberg FDR control (S22). Local Moran's I as a diagnostic for outliers (S21). Weights, distance band and FDR level: Stage 12 |
| Unit | Class (hot / not significant / cold) plus z-score |
| Grain | Spatial unit, or a coarsened grid for pixel-level testing (Stage 12) |
| Comparability | Within an AOI-season-year. Persistence across years is a later trend increment |
| Masks | Units below the minimum valid-pixel share are excluded and flagged, not classed as "not hot" |
| Confounders | Weight-matrix choice; MAUP (S23); edge effects at the AOI boundary; multiple testing (S22) |
| Uncertainty | Adjusted p-value; class stability under alternative weights (Stage 12); confidence class |
| Cannot claim | A hotspot is a **relative surface-heat cluster**, not a health impact, not an absolute danger threshold, and not proof of a cause |

### E1. Population exposure

| Field | Specification |
| --- | --- |
| Capability / question | Exposure scoring. BQ2 |
| Quantity | Constructed: modelled residential population in hot areas |
| Candidate inputs | WorldPop population counts ~100 m (S18, modelled). H1/H3. Official census tables if Stage 03 finds them |
| Formula family | Population in hotspot cells per unit, and population-weighted mean ΔLST per unit. The exact form is set in Stage 13 |
| Unit | Persons. K (population-weighted) |
| Grain | ~100 m population grid → spatial unit. LST is resampled or aggregated to the population grid with the method recorded |
| Comparability | Across units within a year. Across years only with the same population product version |
| Masks | Units with low valid-pixel share flagged. Zero-population cells kept and labelled |
| Confounders | Population is residential (night) while daytime LST describes a daytime surface. Worker accommodation and transient populations may be misallocated by the model. Grid–unit misalignment |
| Uncertainty | Labelled modelled. Sensitivity to the constrained vs unconstrained variant (Stage 13). Confidence class |
| Cannot claim | Not a count of people affected or harmed. Not individual exposure (indoor/outdoor time and AC are unknown). Modelled population is not a census |

### V1. Vulnerability index

| Field | Specification |
| --- | --- |
| Capability / question | Vulnerability scoring. BQ3 |
| Quantity | **Constructed index**: sensitivity plus lack of adaptive capacity, using a small transparent indicator set (ADR 0006) |
| Candidate inputs | Sensitivity: share of population aged under 5 and 65+ (WorldPop age/sex, S19, modelled). Adaptive capacity: green or vegetated share (land-cover/NDVI source, Stage 03). Further variables only if Stage 03 verifies open, unit-level data (A) |
| Formula family | Normalise each indicator (method from Stage 13), then combine. Additive vs geometric aggregation and weights are set in Stage 13. Every choice is a sensitivity dimension (requirements A2) |
| Unit | Unitless (0–1 or rank) |
| Grain | Spatial unit (aggregated from the ~100 m grid) |
| Comparability | Relative within an AOI and year only. Not comparable across cities or with other published indices |
| Masks | Units with very low population flagged (unstable shares). The minimum is set in Stage 13 |
| Confounders | Variable availability drives the result. MAUP (S23). Modelled age structure may track the census pattern of the covariates rather than local reality. Missing AC, income and health data (A) |
| Uncertainty | Rank range across normalisation, weighting and unit alternatives (A2). Confidence class |
| Cannot claim | **Area vulnerability ≠ individual vulnerability** (ecological fallacy, S24). Not a deprivation, health or social-worth ranking. Not comparable to SoVI (S20) |

### R1. Heat-risk screening composite

| Field | Specification |
| --- | --- |
| Capability / question | Risk ranking and stability. BQ3 |
| Quantity | Constructed: an H × E × V screening operationalisation of the IPCC risk framing (S27) |
| Candidate inputs | H1 (and H2 if available), E1, V1 |
| Formula family | Combination of the normalised H, E and V (form set in Stage 13). Output is a rank with a sensitivity envelope |
| Unit | Unitless rank, or score in 0–1 |
| Grain | Spatial unit |
| Comparability | Within an AOI and year. Rank changes across years are only interpretable with identical configuration |
| Masks | Inherits the component flags. Units failing coverage are ranked "insufficient data", not low risk |
| Confounders | Everything in H1, E1 and V1. Day/night choice for H. Double counting if a variable enters both H and V (e.g. vegetation) |
| Uncertainty | Rank range (min–max or interquartile across alternatives), confidence class |
| Cannot claim | Not a probability of harm, death or illness. Not an operational heat-wave warning. A rank shows relative priority for further assessment only |

### I1. Cooling-intervention screening (first cut)

| Field | Specification |
| --- | --- |
| Capability / question | Intervention screening. BQ4 |
| Quantity | Constructed: a screening priority for (a) tree planting and (b) cool roofs, plus a **transferred** indicative effect range |
| Candidate inputs | Tree/vegetation cover (land-cover/NDVI). Building or roof footprints (OSM or other; availability A, Stage 03). R1 ranks. Literature effect ranges (Stage 15) |
| Formula family | Rule-based eligibility (e.g. low canopy plus plantable open space, or a large flat roof area) intersected with high R1 or H1. Effect = cited literature range, labelled transferred. Rules are set in Stage 15 |
| Unit | Priority class or rank. Effect range in K of **surface** or **air** temperature, exactly as reported by the cited source, never mixed |
| Grain | Spatial unit (screening), optionally building or parcel as an indicative flag only |
| Comparability | Within an AOI and year |
| Masks | Excludes water, protected or restricted areas where data allows (Stage 07/15) |
| Confounders | Tree water demand and irrigation in arid climates (A, Stage 15). Roof height reduces the street-level effect of cool roofs (S25). Surface cooling ≠ pedestrian comfort (Tmrt, S15). Maintenance and feasibility are unknown |
| Uncertainty | The effect range spans the cited studies. Data completeness of footprints and canopy. Confidence class |
| Cannot claim | **An intervention priority is not a design, cost-benefit or guaranteed cooling.** Not a causal estimate for this city. Literature ranges are transferred, not predicted |

## 3. Provisional Rows (deferred capabilities)

| ID | Capability | Increment | Provisional definition | Key cannot-claim |
| --- | --- | --- | --- | --- |
| M1 | Heat-risk ML model | Increment 1 (ADR 0001) | Supervised model predicting H1 (or a risk proxy) from features. Spatial block CV vs a simple baseline, recorded seeds (A3) | Predictions are not causal effects. Feature importance ≠ intervention effect |
| T1 | Multi-year heat trends | Later | Per-unit trend of H1 anomalies or ranks across annual composites with identical configuration | A trend across sensor changes is not a climate signal without a cross-calibration check |
| W1 | Heat-wave events | Later (ADR 0002) | Event days from reanalysis or station air temperature (e.g. ERA5-Land ≈9 km, S9) with LST from those days | Coarse air-temperature thresholds are not neighbourhood exposure |
| X1 | Reanalysis heat-stress context | Not selected (ADR 0004 option C) | City-scale UTCI or heat index from ERA5/ERA5-Land as background only (S15, S16) | Never at neighbourhood level without labelled downscaling |

## 4. Uncertainty and Coverage Fields (ADR 0007)

| Field | Level | Applies to | Definition |
| --- | --- | --- | --- |
| `n_valid` | Pixel | H1, H2 | Count of valid observations in the window |
| `lst_iqr_k` | Pixel | H1, H2 | IQR of valid LST observations (K) |
| `st_qa_median_k` | Pixel | H1 | Median Landsat `ST_QA` across valid observations (K) |
| `valid_pixel_share` | Unit | H1, H2, H3, E1, R1 | Share of unit pixels with `n_valid ≥` minimum (P, Stage 12) |
| `scene_count` | Product | All | Number of scenes contributing |
| `rank_range` | Unit | V1, R1, I1 | Min–max (and IQR) of the unit's rank across sensitivity alternatives |
| `input_modelled` | Product | E1, V1, R1 | Flags for modelled inputs |
| `confidence_class` | Unit | All | High / Medium / Low, derived from the fields above. Rules set in Stages 12–13 (P). Never shown without the underlying fields being available |

## 5. Mandatory Cannot-claim Statements (all outputs)

1. **LST ≠ air temperature**, and LST ≠ human thermal stress.
2. **A hotspot ≠ a health impact.**
3. **Area vulnerability ≠ individual vulnerability.**
4. **An intervention priority ≠ a design or guaranteed cooling.**
5. Coarse reanalysis ≠ neighbourhood information.
6. Association ≠ causation.

## 6. Open Measurement Questions

| Question | Owner stage |
| --- | --- |
| Summer clear-sky Landsat scene count and `ST_QA` distribution over the candidate AOI | 03 |
| ECOSTRESS night-scene count, acquisition-hour spread and QC quality in summer, which decides whether H2 is kept | 03 |
| Dust/haze frequency and residual-contamination check method | 03, 10 |
| Urban mask source (WorldCover vs GHSL) and the water mask | 03, 04 |
| WorldPop UAE age/sex availability and year alignment | 03 |
| Exact summer months and night acquisition window | 04 |
| Spatial unit and minimum population or valid-pixel thresholds | 04, 12, 13 |
| Gi\* weights, FDR level and coarsening grain | 12 |
| Normalisation, weights and aggregation for V1 and R1 | 13 |
| Confidence-class rules | 12, 13 |
| Independent reference for A1 (MODIS/ECOSTRESS cross-check and/or stations) | 03, 12 |
| Effect-size literature and tree water-demand evidence | 15 |
