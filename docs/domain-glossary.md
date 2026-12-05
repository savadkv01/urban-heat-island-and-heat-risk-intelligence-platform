# Domain Glossary

- Stage: 02-domain-and-measurement
- Status: approved plan, written 2026-12-05
- Companion documents: [measurement-spec.md](measurement-spec.md), [domain-knowledge.md](domain-knowledge.md)

> **Evidence labels.** `V` = verified against the cited source (all accessed **2026-12-05**); `V2` = verified via a secondary source that cites the primary; `A` = assumption to verify in a later stage; `P` = proposed project convention (not a fact). Source keys (S1…) resolve in [Sources](#sources).
>
> Sensor and product facts are **candidate** properties. Stage 03 verifies them against data and the user approves sources.

## 1. Sensors and Data

| Term | Definition | Evidence |
| --- | --- | --- |
| Landsat Collection 2 Level-2 Surface Temperature (L2 ST) | USGS land-surface-temperature product for Landsat 4–9, derived from Level-1 thermal bands, TOA reflectance and brightness temperature, ASTER GED emissivity, ASTER NDVI and reanalysis atmospheric profiles. Stored as scaled integers: `ST(K) = DN × 0.00341802 + 149.0`. | V: S1 |
| `ST_QA` | Per-pixel uncertainty of the L2 ST value in Kelvin, built from uncertainty values and distance to cloud. Higher means less certain. | V: S2 |
| `QA_PIXEL` | Landsat Collection 2 per-pixel bit-packed quality band (fill, cloud, cloud shadow, etc.), carried unchanged into Level-2. | V: S2 |
| TIRS native vs delivered resolution | Landsat 8/9 thermal bands are acquired at **100 m** and **resampled to 30 m** in the delivered product. A 30 m ST pixel does **not** hold 30 m-independent thermal information. | V2: S3 (citing USGS) |
| Landsat 8/9 overpass | Sun-synchronous, descending equator crossing about **10:00 local time (±15 min)**. Each satellite has a 16-day repeat; together they revisit every 8 days. Routine acquisition is daytime. | V: S4 |
| ECOSTRESS | Thermal radiometer on the International Space Station. The ECO_L2T_LSTE v002 product gives LST and emissivity from five thermal bands using a Temperature–Emissivity Separation (TES) algorithm, tiled at **70 m**. | V: S5 |
| ISS precessing orbit | The ISS orbit is not sun-synchronous. It passes a location at **different times of day**, including night, so ECOSTRESS sampling is irregular in time. | V2: S6 |
| MODIS LST (MOD11/MYD11) | Daily LST at **1 km** (split-window algorithm) from Terra and Aqua, with day and night observations. MOD11A2 is a simple 8-day average of daily pixels. | V: S7, S8 |
| VIIRS LST | Successor-family LST from Suomi NPP / NOAA-20/21 VIIRS, about 1 km class. Exact product (e.g. VNP21) to be profiled in Stage 03. | A |
| ERA5-Land | ECMWF land reanalysis at **≈9 km (~0.08°)**, hourly, ocean-masked. A modelled, observation-constrained product, not a measurement at a point. | V: S9 |
| ERA5 | ECMWF global reanalysis at ≈31 km. Its ensemble (EDA) provides uncertainty information that ERA5-Land lacks. | V: S9 |
| NASA POWER | Meteorology at **0.5° × 0.625°** (MERRA-2-based) and solar at 1° × 1°. Values are revised as MERRA-2 replaces quick-look data. | V: S10 |
| ASTER GED | ASTER Global Emissivity Database: a mean composite of ASTER emissivity at 100 m. Used by Landsat L2 ST as its emissivity input. | V: S1, S17 |
| WorldPop population counts | Modelled people-per-pixel grids at about **100 m** (3 arc-second), produced by Random Forest-based dasymetric redistribution of census totals. Constrained variants place population only in mapped settlements. CC BY 4.0 for the listed datasets. | V: S18 |
| WorldPop age and sex structures | Modelled people-per-pixel counts by sex and age group (0–1, 1–4, then 5-year bands up to 90+) at about 100 m. | V: S19 (country availability for UAE: A, Stage 03) |
| STAC | SpatioTemporal Asset Catalog: the metadata standard used for upstream discovery and the local catalogue of published rasters. | P (project frame) |

## 2. Temperature Types

| Term | Definition | Can it be satellite-derived? | Evidence |
| --- | --- | --- | --- |
| Brightness temperature (BT) | Temperature of a blackbody emitting the observed radiance at the sensor, before emissivity and atmospheric correction. | Yes (Level-1) | V: S1 (BT is an input to L2 ST) |
| Land-surface temperature (LST) | Radiometric **skin** temperature of the surface seen by the sensor (roofs, roads, canopy tops, sand), after atmospheric and emissivity correction. | Yes | V: S1, S5 |
| Air temperature (2 m) | Temperature of air about 2 m above ground. From stations or reanalysis. | No (not directly) | V: S9 (ERA5-Land variable family) |
| Mean radiant temperature (Tmrt) | Uniform enclosure temperature that would give the same radiant heat exchange as the real environment. Integrates short- and long-wave fluxes, including from hot surfaces. A UTCI input. | No (needs modelling) | V: S15 |
| Heat index (NWS) | Apparent temperature **in shade** from air temperature and relative humidity: a Steadman simple form below 80 °F, otherwise the 9-term Rothfusz regression with humidity adjustments. Invalid beyond the data range Steadman considered. | No | V: S16 |
| WBGT | Occupational heat-stress index. Outdoors: `0.7·T_nwb + 0.2·T_g + 0.1·T_db` (natural wet-bulb, globe and dry-bulb temperatures). | No | V2: S26 (citing OSHA Technical Manual / ISO 7243) |
| UTCI | Universal Thermal Climate Index: the air temperature of a reference environment that gives the same physiological response. Inputs: air temperature, Tmrt, wind speed (10 m) and humidity. | No | V: S15 |

**Key rule:** LST ≠ air temperature ≠ thermal stress. No product in this project labels LST as "felt" temperature. See [measurement-spec.md](measurement-spec.md).

## 3. Spatial Reference

| Term | Definition | Evidence |
| --- | --- | --- |
| Native resolution | Ground footprint at which the sensor actually resolves radiance (Landsat TIRS: 100 m). | V2: S3 |
| Product grid | Pixel spacing of the delivered product (Landsat L2 ST: 30 m; ECOSTRESS tiled: 70 m). It may be finer than the native resolution. | V: S1, S5 |
| Analysis grain | Spatial unit on which a project indicator is computed and reported (pixel, H3 cell, neighbourhood). Chosen in Stage 04. | P |
| Area of interest (AOI) | Versioned polygon bounding the analysis. Chosen in Stage 04. | P |
| Spatial unit | Polygon or cell to which pixel values are aggregated for exposure, vulnerability and risk. Administrative neighbourhood or a labelled fallback (H3 or grid). | P (ADR 0001) |
| MAUP | Modifiable areal unit problem: results change with the **scale** (unit size) and **zoning** (unit boundaries) of aggregation. Openshaw (1984) called areal units "arbitrary, modifiable". The recommended mitigation is sensitivity analysis across units. | V2: S23 |
| Zonal statistics | Summaries (mean, median, percentiles, valid share) of raster pixels within a polygon. | P (standard practice) |

## 4. Observation Quality

| Term | Definition | Evidence |
| --- | --- | --- |
| Valid observation | A pixel-date value that passes the cloud, shadow, fill and quality masks and the uncertainty limits set in the measurement spec. | P |
| Valid-observation count (`n_valid`) | Number of valid observations per pixel in a composite window. | P |
| Valid-pixel share | Fraction of pixels in a unit with `n_valid ≥` a minimum (minimum set in Stage 12). | P |
| Composite | Per-pixel statistic (here the **median**, ADR 0005) over valid observations in a season window. | P (ADR 0005) |
| Inter-scene variability | Spread (IQR or SD) of valid observations per pixel. It shows weather, phenology and residual contamination. | P (ADR 0007) |
| Residual (undetected) cloud | Cloud missed by masks. Biases LST **cold** because cloud tops are colder than the surface. | A (general remote-sensing knowledge; to cite in Stage 10) |
| Dust / aerosol bias | Unmodelled dust aerosol can bias thermal-infrared LST, by up to about −3 K at nadir in simulation. Operational LST products degrade under heavy dust load. | V: S13, S14 |

## 5. Arid and Coastal Confounders

| Term | Effect on LST interpretation | Evidence |
| --- | --- | --- |
| Quartz-sand emissivity | Desert sands have narrow-band emissivity **< 0.85** in the 8–9.5 µm quartz reststrahlen band. Vegetation and water are > 0.95. Emissivity errors become LST errors, largest over bare sand. | V: S17 |
| Daytime surface urban cool island (SUCI) | In Abu Dhabi, the daytime SUHI is **inverted**: urban areas are 5–6 K cooler than sandy surroundings in summer, while at night downtown is 2–3 K warmer. In arid climates globally, SUHI is weakest at about 10:30 and strongest at about 22:30 local time. | V: S11, S12 |
| Irrigation | Irrigated lawns, parks and agriculture cool the surface through evapotranspiration, partly decoupling LST from built form. | A (to cite in Stage 15) |
| Coastal humidity and sea breeze | Raise air humidity (and heat-stress indices) near the coast and change air temperature patterns that LST does not capture. | A (to cite in Stages 03/12) |
| Construction sites and bare plots | Bare, disturbed soil behaves like desert surfaces: hot in the day, with low emissivity. Can be misread as built hotspots. | A |
| Tower shadows | Shaded pixels at overpass time read cool. The shadow geometry changes with sun angle, so LST at 10:00 underrepresents afternoon solar load. | A |
| Anthropogenic heat | Waste heat from air-conditioning and traffic, most visible at night. Not separable in LST. | A |
| Metal and low-emissivity roofs | Low broadband emissivity and high reflectance give LST values that may not match pedestrian heat. | A (to cite in Stage 15) |

## 6. Exposure and Vulnerability

| Term | Definition | Evidence |
| --- | --- | --- |
| Risk (IPCC framing) | Climate risk results from the interaction of **hazard**, **exposure** and **vulnerability**. The project's "H × E × V" composite is a screening operationalisation, not the IPCC's own metric. | V: S27 |
| Hazard | Here: the summer surface-heat signal from LST (day primary, night supplementary; ADR 0004). | P |
| Exposure | People (modelled population) present where the hazard occurs. Night-time residential population is used, not daytime workers (A; Stage 13 may revisit). | P |
| Sensitivity | Characteristics that raise harm per unit exposure, such as very young or old age, health conditions and outdoor work. | P (indicator set: ADR 0006) |
| Adaptive capacity | Ability to cope, such as green space, cooling access, housing quality and income. Most of these are unavailable as open data (A). | P |
| Vulnerability | Sensitivity combined with (lack of) adaptive capacity. | P |
| Constructed index | A composite whose value depends on variable choice, normalisation, weighting and aggregation. SoVI (Cutter et al. 2003) reduced 42 variables to 11 factors in an additive model, and is a relative measure. | V: S20 |
| Modelled population | A gridded estimate, not a count. WorldPop redistributes census totals with covariates. | V: S18 |
| Ecological fallacy | Inferring individual-level relationships from area-level associations (Robinson 1950). Area scores do not describe individuals. | V2: S24 |

## 7. Spatial Statistics

| Term | Definition | Evidence |
| --- | --- | --- |
| Spatial autocorrelation | Nearby values are more similar (positive) or dissimilar (negative) than random. It breaks the independence assumptions of ordinary tests and of random cross-validation. | V: S21 (context) |
| Spatial weights matrix | Defines the neighbours (contiguity, k-nearest, distance band). Results depend on this choice. | V: S21 (context) |
| Getis-Ord Gi\* | Local statistic. It tests whether the sum of values in a location's neighbourhood, **including itself**, is higher or lower than expected under randomness. Reported as a z-score: high = hot spot, low = cold spot. | V: S21 (citing Getis & Ord 1992, Ord & Getis 1995) |
| Local Moran's I (LISA) | Local indicator of spatial association that decomposes global Moran's I. Finds high-high and low-low clusters **and** spatial outliers (high-low, low-high). | V: S21 |
| Multiple testing | One test per location inflates false positives. Local statistics are also correlated with each other. | V: S21, S22 |
| False discovery rate (FDR) | Expected proportion of false rejections among rejections. The Benjamini–Hochberg step-up procedure controls it with more power than Bonferroni. | V: S22 |
| Spatial block cross-validation | Cross-validation with spatially separated folds, used to avoid optimistic scores under autocorrelation. Increment 1 (ADR 0001). | P (requirements A3) |

## 8. Interpretation Terms

| Term | Definition | Evidence |
| --- | --- | --- |
| Surface UHI (SUHI) intensity | LST difference between urban and non-urban pixels. Chakraborty & Lee (2019) define it within each urban extent. | V: S12 |
| Intra-urban LST anomaly | LST of a pixel or unit relative to the distribution of **urban** pixels in the same AOI and composite (e.g. a z-score or percentile). Primary hazard indicator here (ADR 0004). It avoids the rural-reference problem in arid settings. | P (ADR 0004), motivated by V: S11, S12 |
| Rural-reference problem | SUHI depends on how "rural" is defined (buffer, land cover, elevation, water). In deserts the rural reference is hot bare sand, which inverts daytime SUHI. | V: S11, S12 |
| Hotspot (this project) | A unit or pixel cluster that is significantly high on the intra-urban anomaly by Gi\* with FDR control, persistent in the summer median composite. Exact parameters: Stage 12. | P (ADR 0005) |
| Screening signal | Output intended to rank where to look first. It is not a design, diagnosis or causal estimate. | P (requirements §1) |
| Transferred effect size | Cooling estimate taken from literature in another context. It is reported as a cited range, not a prediction. | P (requirements A5) |
| Association vs causation | Correlation between, for example, tree cover and LST does not show that changing one changes the other. Confounding (irrigation, land use, building form) is likely. | P (contract rule) |
| Confidence class | A three-level summary label (High / Medium / Low) derived from coverage, variability, retrieval uncertainty and rank stability (ADR 0007). Rules are set in Stages 12–13. | P (ADR 0007) |

## Sources

All accessed **2026-12-05**.

| Key | Source |
| --- | --- |
| S1 | USGS, *Landsat Collection 2 Surface Temperature*. <https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-temperature> |
| S2 | USGS, *Landsat Collection 2 Quality Assessment Bands*. <https://www.usgs.gov/landsat-missions/landsat-collection-2-quality-assessment-bands> |
| S3 | Sentinel Hub docs, *Landsat 8-9 Level 2* ("TIRS bands are acquired at 100 meter resolution, but are resampled to 30 meter", citing USGS). <https://docs.sentinel-hub.com/api/latest/data/landsat-8-l2/>. Secondary. |
| S4 | ESA Earth Online, *Landsat-9 Overview* (10:00 descending crossing; 16-day repeat, 8-day with Landsat 8). <https://earth.esa.int/eogateway/missions/landsat-9/description> |
| S5 | NASA Earthdata, *ECOSTRESS Tiled LST&E Instantaneous L2 Global 70 m V002 (ECO_L2T_LSTE)*. <https://www.earthdata.nasa.gov/data/catalog/lpcloud-eco-l2t-lste-002> |
| S6 | Li et al. (2021), *ECOSTRESS estimates gross primary production … for different times of day*, Remote Sensing of Environment. <https://www.sciencedirect.com/science/article/pii/S003442572100078X>; UCSB PIE Lab note on the ISS precessing orbit. Secondary. |
| S7 | NASA MODIS, *MOD11 Land Surface Temperature & Emissivity*. <https://modis.gsfc.nasa.gov/data/dataprod/mod11.php> |
| S8 | NASA Earthdata, *MOD11A2 v061*. <https://www.earthdata.nasa.gov/data/catalog/lpcloud-mod11a2-061> |
| S9 | ECMWF, *ERA5-Land: data documentation*. <https://confluence.ecmwf.int/spaces/CKB/pages/140385202/ERA5-Land+data+documentation> |
| S10 | NASA POWER, *Docs: Data Services*. <https://power.larc.nasa.gov/docs/services/> |
| S11 | Lazzarini, Marpu & Ghedira (2013), *Temperature-land cover interactions: the inversion of urban heat island phenomenon in desert city areas*, Remote Sensing of Environment 130. <https://www.sciencedirect.com/science/article/pii/S0034425712004312>; abstract via NASA MODIS publications. |
| S12 | Chakraborty & Lee (2019), *A simplified urban-extent algorithm to characterize surface urban heat islands on a global scale …*, Int. J. Applied Earth Observation and Geoinformation 74. <https://www.sciencedirect.com/science/article/pii/S0303243418304653> |
| S13 | IEEE Xplore 10640445, *Influence Study of Adjacency Effect Caused by Dust Aerosols on Thermal Infrared LST Retrieval* (bias up to −3 K at nadir in simulation). <https://ieeexplore.ieee.org/document/10640445> |
| S14 | IEEE Xplore 10089550, *Impact of High Concentrations of Saharan Dust Aerosols on Infrared-Based LST Products*. <https://ieeexplore.ieee.org/document/10089550> |
| S15 | Bröde et al. (2012), *Deriving the operational procedure for the UTCI*, Int. J. Biometeorology. <https://pubmed.ncbi.nlm.nih.gov/21626294/> |
| S16 | NOAA WPC, *The Heat Index Equation*. <https://www.wpc.ncep.noaa.gov/html/heatindex_equation.shtml> |
| S17 | NASA JPL, *Joint Emissivity Database Initiative*. <https://emissivity.jpl.nasa.gov/>; NASA Terra, *ASTER Global Emissivity Database*. <https://terra.nasa.gov/news/aster-global-emissivity-database-100-times-more-detailed-than-its-predecessors> |
| S18 | WorldPop, *Population Counts*. <https://hub.worldpop.org/geodata/summary?id=50680>; Source Cooperative mirror (CC BY 4.0). <https://source.coop/wfp/wp-pop-icunadj> |
| S19 | WorldPop, *Age and sex structures*. <https://hub.worldpop.org/geodata/summary?id=81563> |
| S20 | Cutter, Boruff & Shirley (2003), *Social Vulnerability to Environmental Hazards*, Social Science Quarterly 84(2). <https://www.jstor.org/stable/42955868> |
| S21 | Anselin (1995), *Local Indicators of Spatial Association—LISA*, Geographical Analysis 27(2). <https://onlinelibrary.wiley.com/doi/pdf/10.1111/j.1538-4632.1995.tb00338.x> |
| S22 | Benjamini & Hochberg (1995), *Controlling the False Discovery Rate*, JRSS-B 57(1). <https://academic.oup.com/jrsssb/article/57/1/289/7035855> |
| S23 | Wikipedia, *Modifiable areal unit problem* (quoting Openshaw 1984). <https://en.wikipedia.org/wiki/Modifiable_areal_unit_problem>. Secondary. |
| S24 | Geography & Geology Encyclopedia, *Modifiable areal unit problem* (summarising Robinson 1950). <http://www.geodz.com/eng/d/modifiable-areal-unit-problem/modifiable-areal-unit-problem.htm>. Secondary. |
| S25 | Santamouris (2014), *Cooling the cities – A review of reflective and green roof mitigation technologies …*, Solar Energy 103. <https://www.sciencedirect.com/science/article/pii/S0038092X12002447> |
| S26 | CASRAI, *WBGT formula & limits* (citing the OSHA Technical Manual). <https://casrai.org/guides/wbgt>. Secondary. |
| S27 | IPCC AR6 WGII, *Annex II: Glossary*. <https://www.ipcc.ch/report/ar6/wg2/chapter/annex-ii/> |

Secondary sources (S3, S6, S23, S24, S26) should be replaced with primary citations when a later stage relies on the exact wording.
