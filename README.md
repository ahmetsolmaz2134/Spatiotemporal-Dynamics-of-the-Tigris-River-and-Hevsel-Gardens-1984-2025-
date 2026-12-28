# Spatiotemporal Dynamics of the Tigris River and Hevsel Gardens (1984–2025)

### A Google Earth Engine-Based Remote Sensing Assessment of Vegetation, Surface Water and Built-Up Surface Characteristics in Diyarbakır, Türkiye

**Author:** Ahmet Solmaz  
**Study Period:** 1984–2025  
**Study Area:** Tigris River Corridor and Hevsel Gardens, Diyarbakır, Türkiye  
**Platform:** Google Earth Engine  
**Satellite Data:** Landsat 5 TM, Landsat 7 ETM+, Landsat 8 OLI and Landsat 9 OLI-2  
**Spatial Resolution:** 30 m

---

## 1. Abstract

This study investigates the long-term spatiotemporal dynamics of vegetation, surface-water-related spectral characteristics, and built-up surface responses in the Tigris River corridor and Hevsel Gardens, Diyarbakır, southeastern Türkiye, between 1984 and 2025.

The analysis is based on Landsat satellite observations processed through Google Earth Engine (GEE). Three spectral indices were evaluated: the Normalized Difference Vegetation Index (NDVI), Modified Normalized Difference Water Index (MNDWI), and Normalized Difference Built-up Index (NDBI).

The research covers 42 annual observations using imagery acquired between May and September. Annual index values were evaluated separately for Hevsel Gardens and the Tigris River corridor.

Long-term temporal patterns were investigated using the Mann–Kendall trend test, Sen's slope estimator, and Pettitt change-point test. In addition, two periods, 1984–2004 and 2005–2025, were compared to identify changes in spectral characteristics.

The results indicate increasing NDVI trends and decreasing MNDWI and NDBI trends in both study areas. The magnitude of these changes differs between Hevsel Gardens and the Tigris River corridor.

## 2. Study Area

The study focuses on two interconnected geographical environments in Diyarbakır, Türkiye.

### Hevsel Gardens

Hevsel Gardens represents a historically significant agricultural and vegetation landscape located along the Tigris River. Its vegetation-related spectral characteristics are examined through annual NDVI observations.

### Tigris River Corridor

The Tigris River corridor includes the river channel and surrounding landscape. The analysis investigates long-term changes in vegetation, water-related spectral responses, and built-up surface characteristics.

### Study Area Visualization

![Study Area Map](./study_area.png)

## 3. Data and Methodology

### 3.1. Landsat Satellite Data

The research uses the Landsat satellite archive to examine long-term environmental changes.

| Satellite | Sensor | Observation period |
|---|---|---|
| Landsat 5 | TM | 1984–2012 |
| Landsat 7 | ETM+ | 1999–2025 |
| Landsat 8 | OLI | 2013–2025 |
| Landsat 9 | OLI-2 | 2021–2025 |

| Parameter | Description |
|---|---|
| Study period | 1984–2025 |
| Temporal resolution | Annual |
| Seasonal window | May–September |
| Spatial resolution | 30 m |
| Annual observations | 42 |
| Total satellite image observations | 487 |
| Minimum annual image count | 6 |
| Maximum annual image count | 20 |
| Processing platform | Google Earth Engine |

### 3.2. Spectral Indices

**Normalized Difference Vegetation Index (NDVI)**

\[
NDVI=\frac{NIR-Red}{NIR+Red}
\]

NDVI is used to investigate vegetation-related spectral characteristics.

**Modified Normalized Difference Water Index (MNDWI)**

\[
MNDWI=\frac{Green-SWIR1}{Green+SWIR1}
\]

MNDWI is used to investigate surface-water-related spectral characteristics.

**Normalized Difference Built-up Index (NDBI)**

\[
NDBI=\frac{SWIR1-NIR}{SWIR1+NIR}
\]

NDBI is used to investigate built-up surface-related spectral characteristics.

### 3.3. Statistical Methods

The following methods are used to evaluate temporal changes:

- Mann–Kendall trend test.
- Sen's slope estimator.
- Pettitt change-point test.
- Kendall's tau coefficient.
- Comparison of 1984–2004 and 2005–2025.
- Comparative analysis of Hevsel Gardens and the Tigris River corridor.

## 4. Annual Spectral Index Results

### 4.1. Annual NDVI, MNDWI and NDBI Dynamics

The following figure presents the annual spectral-index patterns for the two study areas.

![Annual Spectral Index Dynamics](./ee-chart.png)

### 4.2. NDVI Results

The NDVI series demonstrates an increasing trend in both study areas.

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

Hevsel Gardens exhibited a stronger positive NDVI trend than the Tigris River corridor.

The increase in NDVI indicates a strengthening of vegetation-related spectral responses. However, this does not independently demonstrate an increase in natural vegetation cover, since agricultural practices, irrigation, and land-management conditions may also influence NDVI.

### 4.3. MNDWI Results

MNDWI exhibited decreasing trends in both geographical units.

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

The negative MNDWI trends indicate a shift toward more negative water-index values.

These results cannot independently establish a reduction in the actual surface-water area of the Tigris River. A separate water classification and annual area calculation are required for that interpretation.

### 4.4. NDBI Results

NDBI also demonstrated decreasing trends in both study areas.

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

The NDBI series became more negative in both study areas. These patterns represent changes in built-up surface-related spectral responses and should not be interpreted as direct measurements of urban land-cover change.

## 5. Spatial Maps

### 5.1. NDVI Map – 1984

![NDVI 1984](./ndvi_1984.png)

### 5.2. MNDWI Map – 1984

![MNDWI 1984](./mndwi_1984.png)

### 5.3. NDBI Map – 1984

![NDBI 1984](./ndbi_1984.png)

*Additional annual and comparative spatial maps should be added here as they are exported from Google Earth Engine.*

## 6. Temporal Comparison

The annual observations were divided into two periods:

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

The second period exhibited higher average NDVI values and more negative average MNDWI and NDBI values in both study areas.

Hevsel Gardens showed greater differences between the two periods across all three indices.

## 7. Overall Trend Assessment

| Index | Study area | Trend direction | Sen's slope / decade | Pettitt year |
|---|---|---|---:|---:|
| NDVI | Hevsel | Increasing | +0.0401 | 2008 |
| NDVI | Tigris | Increasing | +0.0356 | 2012 |
| MNDWI | Hevsel | Decreasing | -0.0243 | 2007 |
| MNDWI | Tigris | Decreasing | -0.0207 | 2007 |
| NDBI | Hevsel | Decreasing | -0.0192 | 2011 |
| NDBI | Tigris | Decreasing | -0.0150 | 2015 |

The results indicate statistically significant monotonic trends in the six annual index series under the conventional Mann–Kendall test.

The Pettitt test identifies potential temporal shifts between 2007 and 2015, depending on the index and study area.

## 8. Discussion

The findings demonstrate substantial long-term changes in the spectral characteristics of the Tigris River–Hevsel Gardens landscape.

The positive NDVI trends suggest an increase in vegetation-related spectral responses in both study areas. The stronger increase observed in Hevsel Gardens indicates a greater change in its vegetation-related spectral characteristics.

The decreasing MNDWI trends indicate a shift toward more negative water-index values. However, these changes cannot be interpreted directly as a reduction in river discharge or water-surface area.

Similarly, decreasing NDBI values represent changes in built-up surface-related spectral responses rather than validated changes in urban land-cover extent.

The results highlight the importance of combining spectral-index analysis with spatial classification, water-body extraction, and independent validation.

## 9. Limitations

The following limitations should be considered:

1. The analysis is based on annual May–September composites.
2. The number of available satellite images varies between years.
3. Differences between Landsat sensors may influence long-term spectral comparisons.
4. Landsat 7 imagery contains scan-line gaps following the SLC failure.
5. Spectral indices do not independently establish validated land-cover classes.
6. Annual mean index values cannot reconstruct pixel-level spatial trend maps.
7. Mann–Kendall significance estimates may be influenced by serial autocorrelation.
8. Actual changes in water extent and built-up land require additional classification and validation.

## 10. Conclusion

This study evaluated 42 years of Landsat-derived spectral-index observations for Hevsel Gardens and the Tigris River corridor in Diyarbakır, Türkiye.

The main findings are:

- NDVI increased in both study areas.
- Hevsel Gardens exhibited a stronger positive NDVI trend.
- MNDWI decreased in both geographical units.
- NDBI also demonstrated decreasing trends.
- Pettitt tests identified potential temporal shifts between 2007 and 2015.
- The 2005–2025 period exhibited higher average NDVI and more negative MNDWI and NDBI values compared with 1984–2004.

Overall, the findings provide a long-term assessment of spectral changes in the Tigris–Hevsel landscape and establish a basis for further environmental and remote-sensing research.

## 11. Repository Structure

```text
Spatiotemporal-Dynamics-of-the-Tigris-River-and-Hevsel-Gardens/
│
├── README.md
├── Tigris_Hevsel_Indices_1984_2025.csv
├── ee-chart.png
├── study_area.png
├── ndvi_1984.png
├── mndwi_1984.png
└── ndbi_1984.png
```

## 12. Data Availability and Reproducibility

The annual spectral-index dataset is provided in CSV format:

`Tigris_Hevsel_Indices_1984_2025.csv`

The dataset contains annual observations for NDVI, MNDWI, and NDBI in Hevsel Gardens and the Tigris River corridor.

All satellite processing and spatial analysis workflows are designed for Google Earth Engine.

## 13. Keywords

Remote Sensing; Google Earth Engine; Landsat; Tigris River; Hevsel Gardens; Diyarbakır; NDVI; MNDWI; NDBI; Mann–Kendall; Sen's Slope; Pettitt Test; Environmental Change; Spatiotemporal Analysis.

---

**Prepared by Ahmet Solmaz**

Geography | Climatology | Hydroclimatic Research | Remote Sensing | GIS
