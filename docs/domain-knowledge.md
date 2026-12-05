# Domain Knowledge: Learning Companion

A running explainer for a data engineer learning the heat-risk domain. Each stage appends a section. Facts carry source keys from [domain-glossary.md](domain-glossary.md#sources) (accessed 2026-12-05). The measurement rules live in [measurement-spec.md](measurement-spec.md).

## Stage 02: Domain and Measurement (2026-12-05)

### 1. What a thermal satellite actually measures

A thermal sensor records **radiance**. Converting radiance to a temperature in two steps:

1. **Brightness temperature:** the temperature a perfect blackbody would need to emit that radiance.
2. **Land-surface temperature (LST):** brightness temperature corrected for the atmosphere (water vapour absorbs and emits thermal radiation) and for **emissivity**, meaning how efficiently the surface emits compared to a blackbody.

Emissivity matters a lot in deserts. Quartz sand has narrow-band emissivity below 0.85 at 8–9.5 µm, while vegetation and water are above 0.95 (S17). If the emissivity input is wrong, the LST is wrong. Landsat L2 ST takes emissivity from ASTER GED, a multi-year composite (S1). A recently built district or a new construction site can therefore carry an emissivity from a different land cover.

**Engineer's analogy:** LST is a *derived* column whose computation joins three upstream inputs (radiance, atmosphere profile, emissivity map). Each input carries its own error and refresh lag.

### 2. Native resolution vs product grid

Landsat 8/9 thermal bands are acquired at 100 m and delivered on a 30 m grid (S3). Resampling makes the grid finer but adds **no** new thermal detail. Two adjacent 30 m pixels are not independent observations. This matters for hotspot statistics (inflated sample size) and for honest labelling.

### 3. Four "temperatures"

| Quantity | What it is | Typical source here |
| --- | --- | --- |
| LST | Skin temperature of roofs, roads, canopy and sand at overpass | Landsat, ECOSTRESS |
| Air temperature | Air at about 2 m | Stations, ERA5-Land (≈9 km) |
| Mean radiant temperature | Net radiant load on a person | Modelled only |
| Heat-stress index (UTCI, WBGT, heat index) | Physiological strain from air temperature, humidity, wind and radiation | Not available at neighbourhood scale here |

A 60 °C asphalt LST and a 42 °C air temperature can occur at the same moment. Neither alone tells you the strain on a person. UTCI needs air temperature, mean radiant temperature, wind and humidity (S15).

### 4. Why the UAE breaks the textbook heat island

The textbook surface urban heat island (SUHI) is "city LST minus rural LST". Around Abu Dhabi the "rural" surface is bare desert. In daytime the sand heats faster than the irrigated, partly shaded city, so the city appears **5–6 K cooler** in summer. At night the pattern flips and downtown is 2–3 K warmer (S11). Globally, arid cities show their weakest SUHI at about 10:30 and their strongest at about 22:30 (S12).

**Design consequence (ADR 0004):** the hazard indicator is an **intra-urban anomaly**: which parts of the city are hotter than the rest of the city. Night LST is added as a supplementary layer if ECOSTRESS gives enough clear night scenes.

### 5. Time of day and sampling

- Landsat 8/9 cross the equator at about 10:00 local time, every 8 days combined (S4). This is mid-morning, before the afternoon peak.
- ECOSTRESS rides the ISS, whose orbit precesses, so it visits at different hours, including at night (S5, S6). This is useful for night coverage but irregular, so a "night" composite pools different hours.
- Never pool day and night into one composite (measurement-spec C4).

### 6. Reanalysis is not a neighbourhood sensor

ERA5-Land runs at ≈9 km and NASA POWER at 0.5° × 0.625° (S9, S10). A single ERA5-Land cell can cover several districts. These products are good for "was this summer hotter than usual?" but cannot say which neighbourhood is hotter. Any downscaling is a model with its own uncertainty.

### 7. Composites and contamination

Summer dust and haze, plus residual cloud, push LST down. Dust can bias LST by up to about −3 K in simulation (S13), and residual cloud reads cold. The per-pixel **median** over the season (ADR 0005) resists a few contaminated dates, whereas a high percentile (P90) or the mean would be pulled by them. The cost is that the median describes a *typical* summer overpass, not the worst day.

### 8. Exposure, vulnerability and constructed indices

- **Risk = hazard × exposure × vulnerability** follows the IPCC framing (S27). Our composite is a screening operationalisation of it, not an IPCC metric.
- **WorldPop** grids are *modelled*: census totals redistributed with covariates by a Random Forest (S18). A cell value is an estimate, not a headcount.
- **Indices are constructed.** SoVI reduced 42 variables to 11 factors and summed them (S20). Changing variables, normalisation or weights changes the rankings. This is why requirement A2 demands sensitivity analysis and ADR 0006 keeps the indicator set small and transparent.
- **MAUP:** results change with unit size and boundaries (S23).
- **Ecological fallacy:** an area score does not describe a person living there (S24).

### 9. Hotspot statistics in one paragraph

Hot pixels cluster (spatial autocorrelation), so "the top 10 % of pixels" is not a hotspot test. **Getis-Ord Gi\*** asks whether a location *and its neighbours* are jointly higher than chance. **Local Moran's I** also finds outliers, such as a cool park inside a hot district (S21). Running one test per location produces many false positives. **Benjamini–Hochberg** controls the false-discovery rate (S22). The choice of neighbourhood definition (weights) changes the answer, so Stage 12 tests alternatives.

### 10. Interventions: surface vs people

- Cool roofs raise albedo and lower roof surface temperature. Their effect on street-level air temperature shrinks as buildings get taller (S25).
- Trees cool through shade and evapotranspiration. In arid cities they need irrigation water (assumption; Stage 15 cites evidence).
- Lower LST does not equal lower pedestrian heat stress, which depends on mean radiant temperature, air temperature, humidity and wind (S15).
- All effect sizes are **transferred** from other studies and reported as ranges (requirements A5).

### 11. Association is not causation

Low tree cover may co-occur with hot LST because of land use, building density, irrigation or soil. A correlation does not show that planting trees at a site will cool it by the observed difference. The MVP makes no causal claims.

### Key terms introduced

LST, brightness temperature, emissivity, ASTER GED, `ST_QA`, native vs product resolution, SUHI, intra-urban anomaly, overpass time, precessing orbit, reanalysis, UTCI, WBGT, heat index, Tmrt, MAUP, ecological fallacy, Gi\*, LISA, FDR, transferred effect size. See [domain-glossary.md](domain-glossary.md).
