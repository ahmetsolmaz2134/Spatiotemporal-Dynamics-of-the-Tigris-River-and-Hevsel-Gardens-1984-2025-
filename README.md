# Spatiotemporal Dynamics of the Tigris River and Hevsel Gardens (1984–2025)

### A Google Earth Engine-Based Remote Sensing Assessment of Vegetation, Surface Water and Built-Up Surface Characteristics in Diyarbakır, Türkiye

<p align="center">
  <img src="outputs/figures/28_annual_index_dynamics.png" width="90%">
</p>

## 1. Abstract

This study investigates the spatiotemporal dynamics of vegetation, surface-water-related spectral characteristics, and built-up surface responses in the Tigris River corridor and Hevsel Gardens, Diyarbakır, southeastern Türkiye, between 1984 and 2025.

The research is based on Landsat satellite imagery processed using Google Earth Engine (GEE). Three spectral indices were examined: the Normalized Difference Vegetation Index (NDVI), Modified Normalized Difference Water Index (MNDWI), and Normalized Difference Built-up Index (NDBI).

A total of 42 annual observations covering the May–September period were evaluated for each study area. Temporal trends were investigated using the Mann–Kendall test and Sen's slope estimator. Potential temporal change points were examined using the Pettitt test. In addition, the periods 1984–2004 and 2005–2025 were compared to identify changes in the long-term spectral characteristics of the study areas.

The results reveal statistically significant increasing NDVI trends and decreasing MNDWI and NDBI trends in both geographical units. Hevsel Gardens exhibits stronger changes in all three indices compared with the Tigris River corridor.

These findings provide a long-term assessment of spectral changes in the Tigris–Hevsel landscape and establish a basis for further spatial classification and environmental change analysis.

## 2. Study Area

The research focuses on two geographical units in Diyarbakır, Türkiye:

- **Hevsel Gardens:** A historically important agricultural and vegetation landscape located along the Tigris River.
- **Tigris River corridor:** The river channel and its surrounding landscape within the study area.

The comparative framework enables the investigation of similarities and differences in the long-term spectral characteristics of these two interconnected environments.

## 3. Data and Methodology

### 3.1. Satellite Data

The study uses Landsat satellite imagery covering 1984–2025.

| Satellite | Sensor | Period |
|---|---|---|
| Landsat 5 | TM | 1984–2012 |
| Landsat 7 | ETM+ | 1999–2025 |
| Landsat 8 | OLI | 2013–2025 |
| Landsat 9 | OLI-2 | 2021–2025 |

**Temporal and spatial characteristics**

| Parameter | Description |
|---|---|
| Study period | 1984–2025 |
| Annual observations | 42 |
| Seasonal window | May–September |
| Spatial resolution | 30 m |
| Total image observations | 487 |
| Minimum annual image count | 6 |
| Maximum annual image count | 20 |
| Mean annual image count | 11.60 |
| Processing platform | Google Earth Engine |

### 3.2. Spectral Indices

**Normalized Difference Vegetation Index (NDVI)**

\[
NDVI = \frac{NIR-Red}{NIR+Red}
\]

NDVI is used to investigate vegetation-related spectral characteristics.

**Modified Normalized Difference Water Index (MNDWI)**

\[
MNDWI = \frac{Green-SWIR1}{Green+SWIR1}
\]

MNDWI is used to investigate surface-water-related spectral characteristics.

**Normalized Difference Built-up Index (NDBI)**

\[
NDBI = \frac{SWIR1-NIR}{SWIR1+NIR}
\]

NDBI is used to investigate built-up surface-related spectral characteristics.

### 3.3. Statistical Methods

The following statistical methods were used to evaluate the annual index series:

- Mann–Kendall trend test.
- Sen's slope estimator.
- Pettitt change-point test.
- Kendall's tau correlation coefficient.
- Comparison of two temporal periods.
- Comparative evaluation of Hevsel Gardens and the Tigris corridor.

Sen's slope values are expressed in index units per decade.

## 4. Results

### 4.1. NDVI Dynamics

The NDVI series demonstrates a statistically significant increasing trend in both study areas.

| Statistic | Hevsel Gardens | Tigris corridor |
|---|---:|---:|
| NDVI (1984) | 0.183 | 0.164 |
| NDVI (2025) | 0.374 | 0.336 |
| Absolute change | +0.191 | +0.172 |
| Long-term mean | 0.284 | 0.261 |
| Sen's slope / decade | +0.0401 | +0.0356 |
| Kendall's tau | +0.751 | +0.686 |
| Mann–Kendall p-value | <0.001 | <0.001 |
| Pettitt change-point | 2008 | 2012 |

The NDVI value of Hevsel Gardens increased from 0.183 in 1984 to 0.374 in 2025, representing an absolute increase of 0.191.

In the Tigris corridor, NDVI increased from 0.164 to 0.336, corresponding to an increase of 0.172.

The Sen's slope estimates indicate a stronger increasing trend in Hevsel Gardens (+0.0401 per decade) compared with the Tigris corridor (+0.0356 per decade).

The findings indicate a substantial increase in vegetation-related spectral values during the study period. However, NDVI increases alone do not demonstrate ecological restoration or an increase in natural vegetation cover. Agricultural activity, irrigation, seasonal conditions, and land-management changes may also influence the observed patterns.

### 4.2. MNDWI Dynamics

MNDWI exhibited statistically significant decreasing trends in both study areas.

| Statistic | Hevsel Gardens | Tigris corridor |
|---|---:|---:|
| MNDWI (1984) | -0.245 | -0.290 |
| MNDWI (2025) | -0.346 | -0.369 |
| Absolute change | -0.101 | -0.079 |
| Long-term mean | -0.291 | -0.323 |
| Sen's slope / decade | -0.0243 | -0.0207 |
| Kendall's tau | -0.777 | -0.684 |
| Mann–Kendall p-value | <0.001 | <0.001 |
| Pettitt change-point | 2007 | 2007 |

Hevsel Gardens experienced a larger negative MNDWI change than the Tigris corridor.

The Sen's slope estimates indicate a decreasing trend of -0.0243 index units per decade in Hevsel Gardens and -0.0207 units per decade in the Tigris corridor.

These results demonstrate a shift toward more negative MNDWI values. Nevertheless, they cannot independently establish a reduction in the actual surface-water area of the Tigris River. A separate water classification procedure and annual area calculation are required for that interpretation.

### 4.3. NDBI Dynamics

NDBI also exhibited statistically significant decreasing trends in both geographical units.

| Statistic | Hevsel Gardens | Tigris corridor |
|---|---:|---:|
| NDBI (1984) | -0.028 | +0.001 |
| NDBI (2025) | -0.115 | -0.069 |
| Absolute change | -0.088 | -0.070 |
| Long-term mean | -0.078 | -0.052 |
| Sen's slope / decade | -0.0192 | -0.0150 |
| Kendall's tau | -0.621 | -0.480 |
| Mann–Kendall p-value | <0.001 | <0.001 |
| Pettitt change-point | 2011 | 2015 |

The NDBI series became more negative in both study areas.

The stronger negative trend in Hevsel Gardens indicates a larger change in its built-up surface-related spectral response.

However, NDBI values alone cannot quantify changes in built-up land area. A validated land-cover classification is necessary to establish actual urban expansion or contraction.

### 4.4. Temporal Comparison: 1984–2004 and 2005–2025

To evaluate long-term changes, the annual observations were divided into two periods.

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

The second period exhibited higher mean NDVI values and more negative mean MNDWI and NDBI values in both study areas.

Hevsel Gardens showed a greater difference between the two periods for all three indices.

### 4.5. Overall Trend Assessment

| Index | Study area | Trend | Sen's slope / decade | Pettitt year |
|---|---|---|---:|---:|
| NDVI | Hevsel | Increasing | +0.0401 | 2008 |
| NDVI | Tigris | Increasing | +0.0356 | 2012 |
| MNDWI | Hevsel | Decreasing | -0.0243 | 2007 |
| MNDWI | Tigris | Decreasing | -0.0207 | 2007 |
| NDBI | Hevsel | Decreasing | -0.0192 | 2011 |
| NDBI | Tigris | Decreasing | -0.0150 | 2015 |

All six annual series show statistically significant monotonic trends at the 0.001 significance level in the conventional Mann–Kendall tests.

The Pettitt test identifies potential temporal shifts between 2007 and 2015, depending on the index and study area.

These dates represent statistical change-point estimates and should not automatically be interpreted as dates of specific environmental events.

## 5. Maps and Spatial Visualizations

The following sections provide the intended spatial map gallery. The corresponding PNG files should be exported from Google Earth Engine and uploaded to the specified repository directories.

### 5.1. Study Area

**Figure 1. Location of the study area**

![Study area location](outputs/maps/01_study_area_location.png)

**Figure 2. Hevsel Gardens study boundary**

![Hevsel Gardens boundary](outputs/maps/02_hevsel_gardens_boundary.png)

**Figure 3. Tigris River corridor study boundary**

![Tigris corridor boundary](outputs/maps/03_tigris_corridor_boundary.png)

### 5.2. NDVI Spatial Distribution

| Year | Hevsel Gardens | Tigris corridor |
|---|---|---|
| 1984 | ![Hevsel NDVI 1984](outputs/maps/04_hevsel_ndvi_1984.png) | ![Tigris NDVI 1984](outputs/maps/07_tigris_ndvi_1984.png) |
| 2004 | ![Hevsel NDVI 2004](outputs/maps/05_hevsel_ndvi_2004.png) | ![Tigris NDVI 2004](outputs/maps/08_tigris_ndvi_2004.png) |
| 2025 | ![Hevsel NDVI 2025](outputs/maps/06_hevsel_ndvi_2025.png) | ![Tigris NDVI 2025](outputs/maps/09_tigris_ndvi_2025.png) |

### 5.3. MNDWI Spatial Distribution

| Year | Hevsel Gardens | Tigris corridor |
|---|---|---|
| 1984 | ![Hevsel MNDWI 1984](outputs/maps/10_hevsel_mndwi_1984.png) | ![Tigris MNDWI 1984](outputs/maps/13_tigris_mndwi_1984.png) |
| 2004 | ![Hevsel MNDWI 2004](outputs/maps/11_hevsel_mndwi_2004.png) | ![Tigris MNDWI 2004](outputs/maps/14_tigris_mndwi_2004.png) |
| 2025 | ![Hevsel MNDWI 2025](outputs/maps/12_hevsel_mndwi_2025.png) | ![Tigris MNDWI 2025](outputs/maps/15_tigris_mndwi_2025.png) |

### 5.4. NDBI Spatial Distribution

| Year | Hevsel Gardens | Tigris corridor |
|---|---|---|
| 1984 | ![Hevsel NDBI 1984](outputs/maps/16_hevsel_ndbi_1984.png) | ![Tigris NDBI 1984](outputs/maps/19_tigris_ndbi_1984.png) |
| 2004 | ![Hevsel NDBI 2004](outputs/maps/17_hevsel_ndbi_2004.png) | ![Tigris NDBI 2004](outputs/maps/20_tigris_ndbi_2004.png) |
| 2025 | ![Hevsel NDBI 2025](outputs/maps/18_hevsel_ndbi_2025.png) | ![Tigris NDBI 2025](outputs/maps/21_tigris_ndbi_2025.png) |

### 5.5. Spatial Trend and Change Maps

**Figure 22. NDVI spatial trend map**

![NDVI trend map](outputs/maps/22_ndvi_spatial_trend.png)

**Figure 23. MNDWI spatial trend map**

![MNDWI trend map](outputs/maps/23_mndwi_spatial_trend.png)

**Figure 24. NDBI spatial trend map**

![NDBI trend map](outputs/maps/24_ndbi_spatial_trend.png)

**Figure 25. NDVI spatial change (1984–2025)**

![NDVI change](outputs/maps/25_ndvi_change_1984_2025.png)

**Figure 26. MNDWI spatial change (1984–2025)**

![MNDWI change](outputs/maps/26_mndwi_change_1984_2025.png)

**Figure 27. NDBI spatial change (1984–2025)**

![NDBI change](outputs/maps/27_ndbi_change_1984_2025.png)

## 6. Statistical Figures

**Figure 28. Annual spectral-index dynamics (1984–2025)**

![Annual index dynamics](outputs/figures/28_annual_index_dynamics.png)

**Figure 29. NDVI comparison between Hevsel Gardens and the Tigris corridor**

![NDVI comparison](outputs/figures/29_ndvi_comparison.png)

**Figure 30. MNDWI comparison between Hevsel Gardens and the Tigris corridor**

![MNDWI comparison](outputs/figures/30_mndwi_comparison.png)

**Figure 31. NDBI comparison between Hevsel Gardens and the Tigris corridor**

![NDBI comparison](outputs/figures/31_ndbi_comparison.png)

**Figure 32. Mann–Kendall and Sen's slope results**

![Trend statistics](outputs/figures/32_trend_statistics.png)

**Figure 33. Pettitt change-point analysis**

![Pettitt results](outputs/figures/33_pettitt_change_points.png)

**Figure 34. Comparison of the two temporal periods**

![Period comparison](outputs/figures/34_period_comparison.png)

## 7. Discussion

The results demonstrate substantial changes in the long-term spectral characteristics of Hevsel Gardens and the Tigris River corridor.

The increasing NDVI trends indicate a strengthening of vegetation-related spectral responses in both geographical units. The stronger increase in Hevsel Gardens suggests that its vegetation-related spectral characteristics changed more substantially during the study period.

The decreasing MNDWI trends indicate a shift toward more negative water-index values. Nevertheless, this does not independently demonstrate a reduction in the Tigris River's water surface or discharge. Water-body extraction and annual area measurements are required to investigate these changes.

The decreasing NDBI trends similarly indicate changes in built-up surface-related spectral responses. They should not be interpreted as direct measurements of urban land-cover change.

The temporal comparison further demonstrates that the second period (2005–2025) differs from the first period (1984–2004) across all three spectral indices.

Together, these findings provide a comparative assessment of long-term spectral changes in the Tigris–Hevsel landscape.

## 8. Limitations

The following limitations should be considered:

1. The analysis uses annual May–September observations rather than full-year composites.
2. The number of available satellite images differs between years.
3. Differences between Landsat sensors may influence long-term spectral comparisons.
4. Landsat 7 imagery has scan-line gaps following the SLC failure.
5. Spectral indices do not independently establish validated land-cover classes.
6. The annual CSV contains area-level index values, not pixel-level classification results.
7. Mann–Kendall significance estimates may be affected by serial autocorrelation.
8. Spatial trend maps require pixel-level annual index processing and cannot be reconstructed from the annual mean CSV alone.

## 9. Conclusion

This study examined 42 years of Landsat-derived spectral-index observations for Hevsel Gardens and the Tigris River corridor in Diyarbakır, Türkiye.

The principal findings are:

- NDVI increased significantly in both study areas.
- Hevsel Gardens exhibited a stronger positive NDVI trend.
- MNDWI decreased significantly in both geographical units.
- NDBI also demonstrated statistically significant decreasing trends.
- Pettitt tests identified potential temporal shifts between 2007 and 2015.
- The 2005–2025 period exhibited higher mean NDVI and more negative MNDWI and NDBI values than 1984–2004.

The findings highlight substantial long-term changes in the spectral characteristics of the Tigris–Hevsel landscape. Further spatial classification, water-body extraction, and validation are necessary to quantify actual changes in water extent, vegetation cover, and built-up land.

## 10. Repository Structure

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
│   ├── 05_spatial_trend_analysis.js
│   └── 06_export_maps_and_figures.js
│
└── outputs/
    ├── maps/
    │   ├── 01_study_area_location.png
    │   ├── 02_hevsel_gardens_boundary.png
    │   ├── 03_tigris_corridor_boundary.png
    │   ├── 04_hevsel_ndvi_1984.png
    │   ├── ...
    │   └── 27_ndbi_change_1984_2025.png
    │
    └── figures/
        ├── 28_annual_index_dynamics.png
        ├── 29_ndvi_comparison.png
        ├── 30_mndwi_comparison.png
        ├── 31_ndbi_comparison.png
        ├── 32_trend_statistics.png
        ├── 33_pettitt_change_points.png
        └── 34_period_comparison.png
```

## 11. Reproducibility and Data Availability

The annual index dataset is provided in CSV format:

`data/Tigris_Hevsel_Indices_1984_2025.csv`

The dataset contains 42 annual observations and six spectral-index variables representing Hevsel Gardens and the Tigris River corridor.

All satellite-image processing and spatial analysis workflows are designed for Google Earth Engine.

The spatial figures listed in this README represent the planned output structure. They should be generated from the corresponding GEE workflows and uploaded to the repository before being treated as completed spatial results.

## 12. Keywords

Remote Sensing; Google Earth Engine; Landsat; Tigris River; Hevsel Gardens; Diyarbakır; NDVI; MNDWI; NDBI; Mann–Kendall; Sen's Slope; Pettitt Test; Environmental Change; Spatiotemporal Analysis.

---

**Prepared by Ahmet Solmaz**  
Geography | Climatology | Hydroclimatic Research | Remote Sensing | GIS
