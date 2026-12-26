
# Spatiotemporal Dynamics of the Tigris River and Hevsel Gardens (1984–2025)

### A Google Earth Engine-Based Remote Sensing Assessment

## 1. Overview

This project investigates the spatiotemporal changes in the Tigris River corridor and Hevsel Gardens in Diyarbakır, southeastern Türkiye, between 1984 and 2025.

Using multi-temporal Landsat satellite imagery and Google Earth Engine (GEE), the study aims to identify changes in surface water extent, vegetation dynamics, and surrounding land surface characteristics.

The research focuses on understanding the long-term environmental transformations of an important fluvial and agricultural landscape.

## 2. Study Area

The study area covers the Tigris River corridor and Hevsel Gardens, located in the Sur district of Diyarbakır, Türkiye.

This landscape represents an important natural and cultural heritage area characterized by:
- Fluvial geomorphological features
- Riparian vegetation
- Agricultural landscapes
- Seasonal surface water dynamics
- Human-environment interactions

## 3. Research Objectives

The main objectives are:

1. To analyze long-term changes in surface water extent.
2. To investigate vegetation dynamics using satellite-derived vegetation indices.
3. To identify spatial and temporal patterns of environmental change.
4. To examine the relationship between surface water and vegetation dynamics.
5. To assess long-term trends and potential change points.

## 4. Data Sources

| Dataset | Application |
|---|---|
| Landsat 5 TM | Historical observations |
| Landsat 7 ETM+ | Historical observations |
| Landsat 8 OLI | Recent observations |
| Landsat 9 OLI-2 | Recent observations |
| Google Earth Engine | Cloud-based processing |

Spatial resolution: 30 meters.

Study period: 1984–2025.

## 5. Methodology

The analysis will be conducted entirely within Google Earth Engine using JavaScript.

### 5.1 Vegetation Analysis

Normalized Difference Vegetation Index (NDVI):

NDVI = (NIR - RED) / (NIR + RED)

This index will be used to evaluate vegetation conditions and long-term vegetation changes.

### 5.2 Surface Water Analysis

Modified Normalized Difference Water Index (MNDWI):

MNDWI = (GREEN - SWIR1) / (GREEN + SWIR1)

This index will be applied to identify surface water extent and its temporal variability.

### 5.3 Built-up Surface Analysis

Normalized Difference Built-up Index (NDBI):

NDBI = (SWIR1 - NIR) / (SWIR1 + NIR)

This index will support the investigation of changes in built-up surface characteristics.

### 5.4 Statistical Analysis

The following statistical approaches are planned:

- Mann-Kendall trend test
- Sen's Slope estimator
- Pettitt change-point test
- Temporal comparisons
- Correlation analysis

These methods will be implemented directly in Google Earth Engine where technically appropriate.

## 6. Google Earth Engine Implementation

All image processing, index calculations, temporal analysis, statistical assessments, and map visualizations will be performed within Google Earth Engine.

No external GIS software is required.

Platform:

https://code.earthengine.google.com/

Programming language: JavaScript.

## 7. Expected Outputs

The project is expected to produce:

- NDVI distribution maps
- MNDWI surface water maps
- NDBI spatial distribution maps
- Annual vegetation change charts
- Surface water change statistics
- Long-term trend maps
- Statistical trend assessment results

## 8. Reproducibility

The analysis will be developed using the Google Earth Engine JavaScript API.

The scripts will be organized into individual stages to facilitate reproducibility and methodological transparency.

## 9. Scientific Contribution

This research aims to contribute to the understanding of long-term environmental changes in the Tigris River corridor and Hevsel Gardens.

By integrating multi-temporal satellite observations with statistical trend analysis, the study seeks to provide a spatially explicit assessment of fluvial and vegetation dynamics.

## 10. Author

**Ahmet Solmaz**

Research Focus:
- Physical Geography
- Geomorphology
- Remote Sensing
- Environmental Change
- Google Earth Engine

## 11. Keywords

Google Earth Engine, Tigris River, Hevsel Gardens, Diyarbakır, Remote Sensing, NDVI, MNDWI, NDBI, Vegetation Dynamics, Surface Water Change, Geomorphology.
