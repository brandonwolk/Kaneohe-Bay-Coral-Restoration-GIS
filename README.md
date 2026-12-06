# Spatial Optimization of Coral Reef Restoration Interventions in Kāneʻohe Bay Under Mid-Century Climate Projections

Welcome to the GitHub repository for my Master of Environmental Studies (MES) capstone thesis at the University of Pennsylvania. This repository houses the reproducible Python preprocessing, climate downscaling, MCDA normalization, and statistical validation pipeline used to evaluate environmental bottlenecks and optimize coral restoration strategies across Kāneʻohe Bay, Oʻahu, Hawaiʻi.

## Repository Overview

The Python workflow is organized into four sequential Jupyter notebooks (`capstone/`) designed to run in Google Colab or a local Python 3.10+ environment:

1. **`01_Data_Ingestion_and_Preprocessing.ipynb`**
   * Void-fills raw 4-meter SOEST/NOAA airborne bathymetric LiDAR (`kaneohe_MB_Lidar_4m.asc` -> `Kaneohe_Bathy_Final.tif`, `EPSG:6634`, `3,531 × 3,853` grid, 16 m²/pixel).
   * Reprojects and clips NOAA NCCOS benthic habitat polygons (`Kaneohe_Benthic.shp`) to the Kāneʻohe Bay study domain (`7,735.31 ha`).

2. **`02_Climate_Projections_and_Delta_Correction.ipynb`**
   * Collapses daily 5-km NOAA Coral Reef Watch (CRW v3.1, 2000–2025) NetCDF archives into historical peak Degree Heating Weeks (`kaneohe_bay_CRW_DHW_2000_2025_max.tif`, `3.56–5.91 °C-weeks`) and mean Sea Surface Temperature (`kaneohe_bay_CRW_SST_2000_2025_mean.tif`, `24.79–25.06 °C`).
   * Connects to the Pangeo CMIP6 cloud catalog (`intake-esm`) to pull `MIROC6` (`r1i1p1f1`, `Omon`, `tos`) projections under `SSP2-4.5` (2025–2050), accumulates 3-month rolling monthly anomalies (`≥ 1.0 °C` above the 1985–2014 Maximum Monthly Mean), and applies curvilinear-safe delta bias correction onto the local NOAA CRW grid (projected 2050 mean DHW: `9.25 °C-weeks`).

3. **`03_MCDA_Spatial_Modeling.ipynb`**
   * Locks all continuous layers onto the 4-meter bathymetric master grid (`EPSG:6634`).
   * Filters PacIOOS Clean Water Branch monitoring records (`PacIOOS_CWB_WaterQuality.csv`) to Kāneʻohe Bay stations (`n = 8` active stations), aggregates by station mean, and interpolates continuous 4-m turbidity and salinity rasters via global `scipy.spatial.cKDTree` Inverse Distance Weighting (`IDW, power = 2`). Computes station-corrected historical SST (`SST_Historical_Corrected.tif`) and Euclidean ocean-to-land distance (`distance_transform_edt`) as standalone diagnostics.
   * Normalizes inputs onto a `0.00–1.00` physiological suitability scale: linear inverse DHW (`0.0–8.0 °C-weeks`), three-tier LiDAR bathymetric depth (`0.5–3.5 m = 1.00`; `0.2–0.5 m` & `3.5–6.0 m = 0.50`; else `0.00`), linear inverse turbidity (`1.5–26.0 NTU`), and forward linear salinity (`20.0–35.0 ppt`).
   * Synthesizes Historical and 2050 `SSP2-4.5` Restoration Suitability Index (RSI) rasters via Analytic Hierarchy Process (AHP) Weighted Linear Combination (`CR = 0.0079 < 0.05`: Biological DHW `54%`, Physical Bathymetry `30%`, Chemical Turbidity `8%`, Chemical Salinity `8%`).

4. **`04_Statistical_Validation.ipynb`**
   * Reproduces Pearson's Chi-Square (`χ²`) tests of independence, pairwise Odds Ratios (`OR`, Woolf 95% CI), and Mantel-Haenszel stratified Odds Ratios (`OR_MH`) from ArcGIS Pro `Tabulate Area` exports across geomorphic zones, benthic cover classes (`m_cover`), and live coral density tiers (`p_cover`).

## ArcGIS Pro Spatial Decision & Blueprint Workflow

Standardized 4-meter GeoTIFFs exported from Python were integrated with `Kaneohe_Benthic.shp` in ArcGIS Pro (v3.x):

* **Weighted Linear Combination & Limiting Factor Analysis (`Raster Calculator`):** Verified continuous Historical and 2050 `SSP2-4.5` RSI grids (`Snap Raster` and `Mask` locked to `Normalized_Depth_Substrate.tif`) and executed pixel-wise nested `Con` diagnostics (`min[Biological, Physical, Chemical]`) to isolate the primary limiting constraint at every 4-m cell.
* **Viability Reclassification (`Reclassify`):** Partitioned continuous RSI scores into three operational tiers: **Unviable / Passive Protection (`RSI ≤ 0.452`)**, **Moderate Active Viability (`0.452 < RSI ≤ 0.600`)**, and **High Active Viability (`RSI > 0.600`)**, where `0.452` represents the empirical non-thermal suitability ceiling in Kāneʻohe Bay.
* **Structural Intervention Routing (`Polygon to Raster` & `Con`):** Rasterized NOAA detailed seafloor structure (`d_struct`, `MAXIMUM_COMBINED_AREA`, 4 m) into `Benthic_Raster` and routed viable marine pixels (`RSI > 0.452`) into four mutually exclusive management codes:
  * **Code 1 (Assisted Gene Flow & Larval Seeding):** Consolidated reef frameworks (*Pavement, Aggregate Reef, Spur and Groove*).
  * **Code 2 (Substrate Engineering):** Shallow unconsolidated soft sediments (*Sand, Mud*).
  * **Code 3 (Algae & Habitat Remediation):** Fragmented reef structures (*Rubble, Individual Patch Reef, Aggregated Patch Reef, Scattered Coral/Rock*).
  * **Code 4 (Passive Protection & Watershed Management):** All unviable pixels (`RSI ≤ 0.452`) and non-target structural classes (*Artificial, Pavement with Sand Channels, Rock/Boulder, Land, Unknown*).
* **Spatial Transitions & Management Blueprint (`Raster Calculator` & `Tabulate Area`):** Built the pixel-level transition matrix (`Historical × 10 + Predictive`) and cross-tabulated 2050 intervention footprints across 61 unique `Zone | m_cover (p_cover)` combinations (`ZDENSITY`).

## Software Architecture & Spatial Standards
* **Spatial Reference System:** NAD83(PA11) / UTM Zone 4N (`EPSG:6634`)
* **Spatial Resolution:** 4.0-meter master grid (16 m² per pixel)
* **Environment:** Python 3.10 (`xarray`, `rioxarray`, `rasterio`, `geopandas`, `pyproj`, `netCDF4`, `intake-esm`, `numpy`, `pandas`, `scipy`); ArcGIS Pro v3.x (`Raster Calculator`, `Reclassify`, `Polygon to Raster`, `Dissolve`, `Tabulate Area`).

## Data Availability
Due to GitHub file size limits, processed GeoTIFF rasters, NetCDF climate arrays, `Tabulate Area` exports, and the master data lineage workbook are archived externally:
* **Zenodo Archive (Data & Lineage):** *[Insert Zenodo DOI link here once minted]*
* **Google Drive Workspace:** Folders `01 Raw Data` through `07 ArcGIS Pro Final Outputs` match the directory paths configured in Notebooks `01`–`04`.

## Key Findings & 2050 Management Blueprint

* **Macro-Scale Thermal Regime Shift & Contraction of Active Space:**
  Under `SSP2-4.5`, thermal stress overtakes physical bathymetric depth as the primary limiting constraint across **97.0%** of Kāneʻohe Bay (up from `35.5%` historically). Viable space for active, in-water restoration (Codes 1–3) contracts by **70.7%**, dropping from `2,566.53 ha` to **`752.90 ha`**, while Passive Protection and Watershed Management (Code 4) expands by `35.1%` to **`6,982.40 ha`** (`90.3%` of the bay).
* **Micro-Scale Targeting Across Geomorphic Niches (Codes 1–3; `χ² = 660,654.89, p < 0.001`):**
  * **Assisted Gene Flow & Larval Seeding (Code 1; `559.41 ha`):** `89.9%` (`502.69 ha`) concentrates along the wave-flushed Barrier Reef Complex (Back Reef, Reef Flat, and Reef Crest), though `93.0%` (`467.42 ha`) of this pavement currently carries macroalgae or turf cover and requires pre-clearing.
  * **Substrate Engineering (Code 2; `145.16 ha`):** `68.3%` (`99.19 ha`) clusters within deep tidal Channels (`51.25 ha`) and adjacent Lagoon margins (`47.94 ha`), where uncolonized channel sediments hold `8.73×` higher viability odds than uncolonized lagoon sediments.
  * **Algae & Habitat Remediation (Code 3; `48.33 ha`):** `94.8%` (`45.84 ha`) localizes on outer Lagoon patch reefs (`33.65 ha`) and the Back Reef (`12.19 ha`), with `80.3%` (`27.03 ha`) of Lagoon Code 3 space directly protecting surviving live coral colonies.
* **Coral Architecture & Resolving Simpson's Paradox:**
  Within historically viable reef footprints (`N = 179,481` pixels), patchy coral mosaics (`10% to <50%` cover) exhibit `1.73×` higher mid-century persistence odds than dense coral frameworks (`≥50%` cover; `OR = 1.73`, 95% CI `[1.68, 1.78]`, `χ² = 1,386.55, p < 0.001`). Bay-wide unadjusted totals invert this pattern due to complete thermal loss across the offshore Bank/Shelf and Fore Reef; stratifying by geomorphic zone via Mantel-Haenszel confirms patchy mosaics retain nearly double the survival odds (`OR_MH = 1.95`).
