# Spatiotemporal Dynamics of the Tigris River and Hevsel Gardens (1984–2025)

### A Google Earth Engine-Based Remote Sensing Assessment of Vegetation, Surface Water, and Built-Up Surface Indices in Diyarbakır, Türkiye

---

## 1. Abstract

This study investigates the long-term spatiotemporal dynamics of the Tigris River corridor and Hevsel Gardens in Diyarbakır, southeastern Türkiye, between 1984 and 2025. The analysis is based on Landsat satellite observations processed through the Google Earth Engine (GEE) platform.

Three spectral indices were examined: the Normalized Difference Vegetation Index (NDVI), Modified Normalized Difference Water Index (MNDWI), and Normalized Difference Built-up Index (NDBI). Annual index values were evaluated separately for Hevsel Gardens and the Tigris River corridor.

The annual dataset consists of 42 observations covering the May–September period. Trend characteristics were assessed using the Mann–Kendall test and Sen's slope estimator, while potential temporal shifts were investigated using the Pettitt test.

The results indicate a substantial increase in NDVI values in both study areas, accompanied by declining MNDWI and NDBI values. These patterns demonstrate significant long-term changes in spectral surface characteristics. However, spectral-index trends alone cannot establish changes in actual water-body area, vegetation composition, or urban land-cover extent. Such interpretations require additional spatial classification and validation.

## 2. Study Area

The research focuses on two interconnected geographical units:

- **Hevsel Gardens:** A historically significant agricultural and vegetation landscape located along the Tigris River.
- **Tigris River corridor:** The river channel and its surrounding landscape within the study area of Diyarbakır.

The comparative approach makes it possible to investigate whether the two geographical units exhibit similar or contrasting temporal patterns.

## 3. Data and Methods

### 3.1. Satellite Data

The study uses Landsat imagery covering 1984–2025:

- Landsat 5 TM
- Landsat 7 ETM+
- Landsat 8 OLI
- Landsat 9 OLI-2

The spatial resolution is 30 m. Annual observations were generated using imagery acquired between May and September.

The uploaded annual dataset contains 42 records and six index variables, together with the annual number of satellite images used.

| Data characteristic | Description |
|---|---|
| Study period | 1984–2025 |
| Temporal resolution | Annual |
| Seasonal window | May–September |
| Number of annual observations | 42 |
| Spatial resolution | 30 m |
| Number of index variables | 6 |
| Total image observations | 487 |
| Annual image count | 6–20 |
| Processing platform | Google Earth Engine |

### 3.2. Spectral Indices

**Normalized Difference Vegetation Index (NDVI)**

\[
NDVI = \frac{NIR-Red}{NIR+Red}
\]

NDVI was used to evaluate vegetation-related spectral characteristics.

**Modified Normalized Difference Water Index (MNDWI)**

\[
MNDWI = \frac{Green-SWIR1}{Green+SWIR1}
\]

MNDWI was used to investigate surface-water-related spectral characteristics.

**Normalized Difference Built-up Index (NDBI)**

\[
NDBI = \frac{SWIR1-NIR}{SWIR1+NIR}
\]

NDBI was used to examine built-up surface-related spectral characteristics.

### 3.3. Statistical Methods

The following methods were applied to the annual index series:

1. Mann–Kendall trend test.
2. Sen's slope estimator.
3. Pettitt change-point test.
4. Comparison of the 1984–2004 and 2005–2025 periods.
5. Comparative assessment of Hevsel Gardens and the Tigris corridor.

Sen's slope is reported in index units per decade. Mann–Kendall p-values are based on the annual series and should be interpreted with consideration of potential serial autocorrelation.

---

## 4. Results

### 4.1. Long-Term NDVI Dynamics

The NDVI results demonstrate a positive long-term trend in both study areas.

| Statistic | Hevsel Gardens | Tigris corridor |
|---|---:|---:|
| NDVI in 1984 | 0.183 | 0.164 |
| NDVI in 2025 | 0.374 | 0.336 |
| Absolute change | +0.191 | +0.172 |
| Mean NDVI | 0.284 | 0.261 |
| Sen's slope / decade | +0.0401 | +0.0356 |
| Mann–Kendall tau | +0.751 | +0.686 |
| Mann–Kendall p-value | <0.001 | <0.001 |
| Pettitt change-point | 2008 | 2012 |

Hevsel Gardens exhibited a greater positive NDVI change than the Tigris corridor. The Sen's slope estimates indicate that the NDVI series increased by approximately 0.0401 index units per decade in Hevsel Gardens and 0.0356 units per decade in the Tigris corridor.

The highest annual NDVI values occurred in 2024:

- Hevsel Gardens: 0.390.
- Tigris corridor: 0.351.

These results indicate a substantial increase in vegetation-related spectral values during the study period. Nevertheless, NDVI increases should not automatically be interpreted as ecological restoration or an increase in natural vegetation. Agricultural activity, irrigation, seasonal conditions, and changes in land management may also influence the observed values.

### 4.2. Long-Term MNDWI Dynamics

MNDWI exhibited a negative trend in both study areas.

| Statistic | Hevsel Gardens | Tigris corridor |
|---|---:|---:|
| MNDWI in 1984 | -0.245 | -0.290 |
| MNDWI in 2025 | -0.346 | -0.369 |
| Absolute change | -0.101 | -0.079 |
| Mean MNDWI | -0.291 | -0.323 |
| Sen's slope / decade | -0.0243 | -0.0207 |
| Mann–Kendall tau | -0.777 | -0.684 |
| Mann–Kendall p-value | <0.001 | <0.001 |
| Pettitt change-point | 2007 | 2007 |

The MNDWI series declined in both geographical units. The strongest negative trend was observed in Hevsel Gardens.

The results indicate a shift toward more negative MNDWI values. However, this does not independently demonstrate a reduction in the surface area of the Tigris River. A separate water-classification procedure and annual area calculation are required to establish changes in water extent.

### 4.3. Long-Term NDBI Dynamics

NDBI also exhibited a negative trend during the study period.

| Statistic | Hevsel Gardens | Tigris corridor |
|---|---:|---:|
| NDBI in 1984 | -0.028 | +0.001 |
| NDBI in 2025 | -0.115 | -0.069 |
| Absolute change | -0.088 | -0.070 |
| Mean NDBI | -0.078 | -0.052 |
| Sen's slope / decade | -0.0192 | -0.0150 |
| Mann–Kendall tau | -0.621 | -0.480 |
| Mann–Kendall p-value | <0.001 | <0.001 |
| Pettitt change-point | 2011 | 2015 |

Both NDBI series became more negative over time. The decline was stronger in Hevsel Gardens.

These values should be interpreted as changes in the spectral response represented by NDBI. They do not independently establish a reduction in built-up land area. A validated land-cover classification is necessary for that purpose.

### 4.4. Comparison Between the Two Periods

The annual series were divided into two periods:

- Period 1: 1984–2004.
- Period 2: 2005–2025.

| Index | Study area | 1984–2004 mean | 2005–2025 mean | Difference |
|---|---|---:|---:|---:|
| NDVI | Hevsel | 0.245 | 0.323 | +0.078 |
| NDVI | Tigris | 0.231 | 0.291 | +0.060 |
| MNDWI | Hevsel | -0.266 | -0.317 | -0.051 |
| MNDWI | Tigris | -0.303 | -0.344 | -0.041 |
| NDBI | Hevsel | -0.061 | -0.095 | -0.034 |
| NDBI | Tigris | -0.042 | -0.061 | -0.019 |

The comparison indicates that the second period had higher average NDVI values and more negative average MNDWI and NDBI values in both study areas.

Hevsel Gardens exhibited a larger difference between the two periods for all three indices.

### 4.5. Summary of Trend Analysis

| Index | Area | Trend direction | Sen's slope / decade | Pettitt year |
|---|---|---|---:|---:|
| NDVI | Hevsel | Increasing | +0.0401 | 2008 |
| NDVI | Tigris | Increasing | +0.0356 | 2012 |
| MNDWI | Hevsel | Decreasing | -0.0243 | 2007 |
| MNDWI | Tigris | Decreasing | -0.0207 | 2007 |
| NDBI | Hevsel | Decreasing | -0.0192 | 2011 |
| NDBI | Tigris | Decreasing | -0.0150 | 2015 |

All six annual series show statistically significant monotonic trends at the 0.001 significance level in the unadjusted Mann–Kendall tests.

Pettitt estimates identify potential temporal shifts. These dates should be considered statistical change-point estimates rather than independently verified environmental event dates.

---

## 5. Figures and Maps

All spatial maps and time-series figures are intended to be stored in the repository's `outputs` directory. The relative image paths below should match the exported filenames.

### 5.1. Study Area Maps

**Figure 1. Location of the study area**

![Study area location map](outputs/maps/01_study_area_location.png)

**Figure 2. Hevsel Gardens study boundary**

![Hevsel Gardens boundary](outputs/maps/02_hevsel_gardens_boundary.png)

**Figure 3. Tigris River corridor study boundary**

![Tigris River corridor boundary](outputs/maps/03_tigris_corridor_boundary.png)

### 5.2. NDVI Maps

**Figure 4. Hevsel Gardens NDVI distribution in 1984**

![Hevsel NDVI 1984](outputs/maps/04_hevsel_ndvi_1984.png)

**Figure 5. Hevsel Gardens NDVI distribution in 2004**

![Hevsel NDVI 2004](outputs/maps/05_hevsel_ndvi_2004.png)

**Figure 6. Hevsel Gardens NDVI distribution in 2025**

![Hevsel NDVI 2025](outputs/maps/06_hevsel_ndvi_2025.png)

**Figure 7. Tigris corridor NDVI distribution in 1984**

![Tigris NDVI 1984](outputs/maps/07_tigris_ndvi_1984.png)

**Figure 8. Tigris corridor NDVI distribution in 2004**

![Tigris NDVI 2004](outputs/maps/08_tigris_ndvi_2004.png)

**Figure 9. Tigris corridor NDVI distribution in 2025**

![Tigris NDVI 2025](outputs/maps/09_tigris_ndvi_2025.png)

### 5.3. MNDWI Maps

**Figure 10. Hevsel Gardens MNDWI distribution in 1984**

![Hevsel MNDWI 1984](outputs/maps/10_hevsel_mndwi_1984.png)

**Figure 11. Hevsel Gardens MNDWI distribution in 2004**

![Hevsel MNDWI 2004](outputs/maps/11_hevsel_mndwi_2004.png)

**Figure 12. Hevsel Gardens MNDWI distribution in 2025**

![Hevsel MNDWI 2025](outputs/maps/12_hevsel_mndwi_2025.png)

**Figure 13. Tigris corridor MNDWI distribution in 1984**

![Tigris MNDWI 1984](outputs/maps/13_tigris_mndwi_1984.png)

**Figure 14. Tigris corridor MNDWI distribution in 2004**

![Tigris MNDWI 2004](outputs/maps/14_tigris_mndwi_2004.png)

**Figure 15. Tigris corridor MNDWI distribution in 2025**

![Tigris MNDWI 2025](outputs/maps/15_tigris_mndwi_2025.png)

### 5.4. NDBI Maps

**Figure 16. Hevsel Gardens NDBI distribution in 1984**

![Hevsel NDBI 1984](outputs/maps/16_hevsel_ndbi_1984.png)

**Figure 17. Hevsel Gardens NDBI distribution in 2004**

![Hevsel NDBI 2004](outputs/maps/17_hevsel_ndbi_2004.png)

**Figure 18. Hevsel Gardens NDBI distribution in 2025**

![Hevsel NDBI 2025](outputs/maps/18_hevsel_ndbi_2025.png)

**Figure 19. Tigris corridor NDBI distribution in 1984**

![Tigris NDBI 1984](outputs/maps/19_tigris_ndbi_1984.png)

**Figure 20. Tigris corridor NDBI distribution in 2004**

![Tigris NDBI 2004](outputs/maps/20_tigris_ndbi_2004.png)

**Figure 21. Tigris corridor NDBI distribution in 2025**

![Tigris NDBI 2025](outputs/maps/21_tigris_ndbi_2025.png)

### 5.5. Spatial Trend Maps

**Figure 22. NDVI spatial trend map**

![NDVI trend map](outputs/maps/22_ndvi_spatial_trend.png)

**Figure 23. MNDWI spatial trend map**

![MNDWI trend map](outputs/maps/23_mndwi_spatial_trend.png)

**Figure 24. NDBI spatial trend map**

![NDBI trend map](outputs/maps/24_ndbi_spatial_trend.png)

**Figure 25. NDVI change map (1984–2025)**

![NDVI change map](outputs/maps/25_ndvi_change_1984_2025.png)

**Figure 26. MNDWI change map (1984–2025)**

![MNDWI change map](outputs/maps/26_mndwi_change_1984_2025.png)

**Figure 27. NDBI change map (1984–2025)**

![NDBI change map](outputs/maps/27_ndbi_change_1984_2025.png)

### 5.6. Annual Time-Series Figures

**Figure 28. Annual NDVI, MNDWI and NDBI dynamics**

![Annual index dynamics](outputs/figures/28_annual_index_dynamics.png)

**Figure 29. Hevsel Gardens and Tigris corridor NDVI comparison**

![NDVI comparison](outputs/figures/29_ndvi_comparison.png)

**Figure 30. Hevsel Gardens and Tigris corridor MNDWI comparison**

![MNDWI comparison](outputs/figures/30_mndwi_comparison.png)

**Figure 31. Hevsel Gardens and Tigris corridor NDBI comparison**

![NDBI comparison](outputs/figures/31_ndbi_comparison.png)

**Figure 32. Mann–Kendall and Sen's slope results**

![Trend statistics](outputs/figures/32_trend_statistics.png)

**Figure 33. Pettitt change-point analysis**

![Pettitt change points](outputs/figures/33_pettitt_change_points.png)

**Figure 34. Period comparison (1984–2004 versus 2005–2025)**

![Period comparison](outputs/figures/34_period_comparison.png)

---

## 6. Discussion

The findings reveal contrasting long-term changes in the spectral characteristics of Hevsel Gardens and the Tigris River corridor.

The positive NDVI trends indicate an increase in vegetation-related spectral values in both areas. The stronger trend observed in Hevsel Gardens suggests that its vegetation-related spectral response changed more substantially than that of the wider river corridor.

The negative MNDWI trends indicate a shift toward more negative water-index values. However, this pattern cannot be interpreted directly as a reduction in river discharge or water-surface area. Seasonal water-level variation, vegetation cover, exposed sediment, and differences in image acquisition conditions may influence the results.

Similarly, the negative NDBI trends indicate changes in built-up surface-related spectral responses, but they cannot independently quantify urban expansion or contraction.

The findings therefore provide a useful basis for further spatial analysis, particularly annual water-body extraction, vegetation-cover classification, and land-cover change detection.

## 7. Limitations

Several limitations should be considered when interpreting the results:

1. The analysis is based on annual May–September composites rather than complete annual observations.
2. The number of satellite images differs between years (6–20 images).
3. Landsat sensors have different spectral response characteristics. Cross-sensor harmonization is important for long-term comparisons.
4. Landsat 7 imagery contains scan-line gaps after the SLC failure in 2003.
5. NDVI, MNDWI, and NDBI are spectral indicators and do not independently represent validated land-cover classes.
6. The annual CSV contains index values, not classified water-area measurements or validated land-cover maps.
7. Temporal autocorrelation may influence conventional Mann–Kendall significance estimates.
8. The spatial trend maps and annual classification products require pixel-level processing and are not derived from the annual mean CSV alone.

## 8. Conclusions

This study evaluated 42 years of Landsat-derived spectral-index observations for Hevsel Gardens and the Tigris River corridor.

The main findings are:

- NDVI increased significantly in both study areas.
- The NDVI increase was stronger in Hevsel Gardens.
- MNDWI decreased significantly in both geographical units.
- NDBI also exhibited a significant negative trend.
- Pettitt tests identified potential temporal shifts between 2007 and 2015, depending on the index and study area.
- The 2005–2025 period exhibited higher mean NDVI and more negative mean MNDWI and NDBI values than 1984–2004.

Overall, the results demonstrate substantial long-term changes in the spectral characteristics of the Tigris River–Hevsel Gardens landscape. Further spatial classification and validation are required to translate these index patterns into quantified changes in water extent, vegetation cover, and built-up land.

## 9. Repository Structure

```text
Spatiotemporal-Dynamics-of-the-Tigris-River-and-Hevsel-Gardens-1984-2025/
│
├── README.md
│
├── data/
│   └── Tigris_Hevsel_Indices_1984_2025.csv
│
├── gee/
│   ├── 01_study_area.js
│   ├── 02_landsat_preprocessing.js
│   ├── 03_spectral_indices.js
│   ├── 04_annual_composites.js
│   ├── 05_spatial_trend_maps.js
│   └── 06_exports.js
│
├── outputs/
│   ├── maps/
│   │   ├── 01_study_area_location.png
│   │   ├── 02_hevsel_gardens_boundary.png
│   │   ├── 03_tigris_corridor_boundary.png
│   │   ├── 04_hevsel_ndvi_1984.png
│   │   ├── ...
│   │   └── 27_ndbi_change_1984_2025.png
│   │
│   ├── figures/
│   │   ├── 28_annual_index_dynamics.png
│   │   ├── ...
│   │   └── 34_period_comparison.png
│   │
│   └── tables/
│       ├── annual_index_statistics.csv
│       ├── mann_kendall_results.csv
│       ├── sen_slope_results.csv
│       └── pettitt_results.csv
│
└── LICENSE
```

## 10. Reproducibility

All satellite image processing and spatial analyses are designed for Google Earth Engine. The annual index dataset is provided as a CSV file to support reproducibility and independent statistical evaluation.

The maps and figures listed in this README are output targets. Each image should be added to the corresponding repository directory after it has been generated and exported from the analysis workflow.

## 11. Keywords

Remote Sensing; Google Earth Engine; Landsat; Tigris River; Hevsel Gardens; Diyarbakır; NDVI; MNDWI; NDBI; Mann–Kendall; Sen's Slope; Pettitt Test; Environmental Change; Spatiotemporal Analysis.

---

**Prepared by Ahmet Solmaz**  
Geography | Climatology | Hydroclimatic Research | Remote Sensing | GIS
