# Spatial Optimization of Coral Reef Restoration Interventions in Kāneʻohe Bay Under Mid-Century Climate Projections

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24905270.svg)](https://doi.org/10.5281/zenodo.24905270)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![ArcGIS Pro](https://img.shields.io/badge/ArcGIS%20Pro-v3.x-0079C1?logo=esri&logoColor=white)](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**Brandon Wolk** · Master of Environmental Studies (MES) Capstone, University of Pennsylvania (2026)  
*Primary Reader: Dr. Jill Ashey · Secondary Reader: Jack Murphy*

---

> [!IMPORTANT]
> **Executive Takeaway:** Under mid-century warming (`CMIP6 MIROC6`, `SSP2-4.5`), thermal stress overtakes physical depth as the primary limiting constraint across **97.0%** of Kāneʻohe Bay (up from `35.5%` historically). Viable space for active, in-water coral restoration contracts by **70.7%** (`2,566.53 ha → 752.90 ha`), requiring managers to concentrate stacked interventions within wave-flushed barrier reef refugia while scaling upland *ahupuaʻa* watershed protection across the remaining `90.3%` of the bay.

This repository houses the reproducible Python preprocessing, climate downscaling, Multi-Criteria Decision Analysis (MCDA) normalization, and statistical validation pipeline used to evaluate environmental bottlenecks and optimize coral restoration strategies across Kāneʻohe Bay, Oʻahu, Hawaiʻi (`7,735.31 ha`).

---

## Key Findings & 2050 Management Blueprint

### Headline Metrics

| Metric | Historical (2000–2025) | Projected (2025–2050, SSP2-4.5) | Shift / Statistical Result |
| :--- | :---: | :---: | :--- |
| **Active Restoration Footprint (Codes 1–3)** | `2,566.53 ha` | **`752.90 ha`** | **−70.7% contraction** |
| **Passive Protection & Watershed (Code 4)** | `5,168.78 ha` | **`6,982.40 ha`** | **+35.1% expansion** (`90.3%` of bay) |
| **Thermal Stress as Primary Bottleneck** | `35.5%` of bay | **`97.0%` of bay** | Regime shift from physical depth (`62.2%`) |
| **Coral Architecture (Patchy vs. Dense)** | `N = 179,481` pixels | — | **`OR = 1.73`** (95% CI `[1.68, 1.78]`); `OR_MH = 1.95` |

### 2050 Intervention Allocation (`χ² = 660,654.89, p < 0.001`)

| Code | Intervention Strategy | Target Seafloor (`d_struct`) | 2050 Area | Micro-Scale Spatial Targeting |
| :---: | :--- | :--- | :---: | :--- |
| **1** | **Assisted Gene Flow & Larval Seeding** | Consolidated reef frameworks (*Pavement, Aggregate Reef, Spur and Groove*) | **`559.41 ha`** | `89.9%` (`502.69 ha`) on the wave-flushed Barrier Reef Complex (Back Reef, Reef Flat, Reef Crest); `93.0%` (`467.42 ha`) currently holds macroalgae/turf and requires pre-clearing. |
| **2** | **Substrate Engineering** | Shallow unconsolidated soft sediments (*Sand, Mud*) | **`145.16 ha`** | `68.3%` (`99.19 ha`) in deep tidal Channels (`51.25 ha`) and Lagoon margins (`47.94 ha`); uncolonized channel sediments hold `8.73×` higher viability odds than lagoon sediments. |
| **3** | **Algae & Habitat Remediation** | Fragmented reef structures (*Rubble, Individual/Aggregated Patch Reef, Scattered Coral/Rock*) | **`48.33 ha`** | `94.8%` (`45.84 ha`) on outer Lagoon patch reefs (`33.65 ha`) and Back Reef (`12.19 ha`); `80.3%` (`27.03 ha`) of Lagoon Code 3 directly protects surviving live coral. |
| **4** | **Passive Protection & Watershed Management** | All unviable pixels (`RSI ≤ 0.452`) & non-target classes | **`6,982.40 ha`** | Protects inner-lagoon broodstock as a candidate Genetic Donor Bank alongside upland *ahupuaʻa* watershed restoration. |

> [!NOTE]
> **Resolving Simpson's Paradox in Coral Architecture:** Within historically viable reef footprints (`N = 179,481` pixels), patchy coral mosaics (`10% to <50%` cover) exhibit `1.73×` higher mid-century persistence odds than dense coral frameworks (`≥50%` cover; `OR = 1.73`, 95% CI `[1.68, 1.78]`, `χ² = 1,386.55, p < 0.001`). Bay-wide unadjusted totals invert this pattern due to complete thermal loss across the offshore Bank/Shelf and Fore Reef; stratifying by geomorphic zone via Mantel-Haenszel confirms patchy mosaics retain nearly double the survival odds (`OR_MH = 1.95`).

---

## End-to-End Modeling Pipeline

```mermaid
flowchart LR
    A["01 Ingestion & LiDAR<br/>4-m Bathymetry & Benthic"] --> B["02 Climate Downscaling<br/>NOAA CRW + CMIP6 MIROC6"]
    B --> C["03 Python MCDA<br/>IDW Water Quality + AHP WLC"]
    C --> D["ArcGIS Pro Blueprint<br/>LFA, RSI > 0.452, Codes 1–4"]
    D --> E["04 Statistical Validation<br/>Chi-Square, OR & Mantel-Haenszel"]
```

### Python Pipeline (`capstone/`)

The reproducible Python workflow is organized into four sequential Jupyter notebooks designed to run in Google Colab or a local Python 3.10+ environment:

1. **`01_Data_Ingestion_and_Preprocessing.ipynb`**
   - Void-fills raw 4-meter SOEST/NOAA airborne bathymetric LiDAR (`kaneohe_MB_Lidar_4m.asc` → `Kaneohe_Bathy_Final.tif`, `EPSG:6634`, `3,531 × 3,853` grid, 16 m²/pixel).
   - Reprojects and clips NOAA NCCOS benthic habitat polygons (`Kaneohe_Benthic.shp`) to the Kāneʻohe Bay study domain (`7,735.31 ha`).
2. **`02_Climate_Projections_and_Delta_Correction.ipynb`**
   - Collapses daily 5-km NOAA Coral Reef Watch (CRW v3.1, 2000–2025) NetCDF archives into historical peak Degree Heating Weeks (`kaneohe_bay_CRW_DHW_2000_2025_max.tif`, `3.56–5.91 °C-weeks`) and mean Sea Surface Temperature (`kaneohe_bay_CRW_SST_2000_2025_mean.tif`, `24.79–25.06 °C`).
   - Connects to the Pangeo CMIP6 cloud catalog (`intake-esm`) to pull `MIROC6` (`r1i1p1f1`, `Omon`, `tos`) projections under `SSP2-4.5` (2025–2050), accumulates 3-month rolling monthly anomalies (`≥ 1.0 °C` above the 1985–2014 Maximum Monthly Mean), and applies curvilinear-safe delta bias correction onto the local NOAA CRW grid (projected 2050 mean DHW: `9.25 °C-weeks`).
3. **`03_MCDA_Spatial_Modeling.ipynb`**
   - Locks all continuous layers onto the 4-meter bathymetric master grid (`EPSG:6634`).
   - Filters PacIOOS Clean Water Branch monitoring records (`PacIOOS_CWB_WaterQuality.csv`) to Kāneʻohe Bay stations (`n = 8` active stations), aggregates by station mean, and interpolates continuous 4-m turbidity and salinity rasters via global `scipy.spatial.cKDTree` Inverse Distance Weighting (`IDW, power = 2`). Computes station-corrected historical SST (`SST_Historical_Corrected.tif`) and Euclidean ocean-to-land distance (`distance_transform_edt`) as standalone diagnostics.
   - Normalizes inputs onto a `0.00–1.00` physiological suitability scale: linear inverse DHW (`0.0–8.0 °C-weeks`), three-tier LiDAR bathymetric depth (`0.5–3.5 m = 1.00`; `0.2–0.5 m` & `3.5–6.0 m = 0.50`; else `0.00`), linear inverse turbidity (`1.5–26.0 NTU`), and forward linear salinity (`20.0–35.0 ppt`).
   - Synthesizes Historical and 2050 `SSP2-4.5` Restoration Suitability Index (RSI) rasters via Analytic Hierarchy Process (AHP) Weighted Linear Combination (`CR = 0.0079 < 0.05`: Biological DHW `54%`, Physical Bathymetry `30%`, Chemical Turbidity `8%`, Chemical Salinity `8%`).
4. **`04_Statistical_Validation.ipynb`**
   - Reproduces Pearson's Chi-Square (`χ²`) tests of independence, pairwise Odds Ratios (`OR`, Woolf 95% CI), and Mantel-Haenszel stratified Odds Ratios (`OR_MH`) from ArcGIS Pro `Tabulate Area` exports across geomorphic zones, benthic cover classes (`m_cover`), and live coral density tiers (`p_cover`).

<details>
<summary><strong>ArcGIS Pro Spatial Decision & Blueprint Workflow (Click to Expand)</strong></summary>

Standardized 4-meter GeoTIFFs exported from Python were integrated with `Kaneohe_Benthic.shp` in ArcGIS Pro (v3.x):

- **Weighted Linear Combination & Limiting Factor Analysis (`Raster Calculator`):** Verified continuous Historical and 2050 `SSP2-4.5` RSI grids (`Snap Raster` and `Mask` locked to `Normalized_Depth_Substrate.tif`) and executed pixel-wise nested `Con` diagnostics (`min[Biological, Physical, Chemical]`) to isolate the primary limiting constraint at every 4-m cell.
- **Viability Reclassification (`Reclassify`):** Partitioned continuous RSI scores into three operational tiers: **Unviable / Passive Protection (`RSI ≤ 0.452`)**, **Moderate Active Viability (`0.452 < RSI ≤ 0.600`)**, and **High Active Viability (`RSI > 0.600`)**, where `0.452` represents the empirical non-thermal suitability ceiling in Kāneʻohe Bay.
- **Structural Intervention Routing (`Polygon to Raster` & `Con`):** Rasterized NOAA detailed seafloor structure (`d_struct`, `MAXIMUM_COMBINED_AREA`, 4 m) into `Benthic_Raster` and routed viable marine pixels (`RSI > 0.452`) into mutually exclusive Management Codes 1–4.
- **Spatial Transitions & Management Blueprint (`Raster Calculator` & `Tabulate Area`):** Built the pixel-level transition matrix (`Historical × 10 + Predictive`) and cross-tabulated 2050 intervention footprints across 61 unique `Zone | m_cover (p_cover)` combinations (`ZDENSITY`).

</details>

---

## Software Architecture & Data Availability

| Component | Specification |
| :--- | :--- |
| **Spatial Reference System** | `NAD83(PA11) / UTM Zone 4N` (`EPSG:6634`) |
| **Spatial Resolution** | 4.0-meter master grid (`3,531 × 3,853` pixels; 16 m²/pixel) |
| **Python Stack** | Python 3.10+ (`xarray`, `rioxarray`, `rasterio`, `geopandas`, `pyproj`, `netCDF4`, `intake-esm`, `numpy`, `pandas`, `scipy`) |
| **GIS Environment** | ArcGIS Pro v3.x (`Raster Calculator`, `Reclassify`, `Polygon to Raster`, `Dissolve`, `Tabulate Area`) |

- **Zenodo Archive (Data Lineage & Metadata):** https://doi.org/10.5281/zenodo.24905270 — Hosts the complete master data lineage workbook (`Master Kaneohe 2050 Data Lineage.xlsx`) documenting all raw sources, normalization thresholds, and processing steps.
- **Reproducible Spatial Outputs:** Due to GitHub file size limits, intermediate GeoTIFF rasters, NetCDF climate arrays, and ArcGIS Pro outputs are not stored in this repository; all spatial layers can be reproduced directly from open-access sources using Notebooks `01`–`04`.

---

## References

<details>
<summary><strong>Poster Reference List (Numbered 1–26 to Match Conference Poster — Click to Expand)</strong></summary>

1. Knowlton, N., et al. (2021). Rebuilding Coral Reefs: A Decadal Grand Challenge. International Coral Reef Society and Future Earth Coasts. https://doi.org/10.53642/NRKY9386
2. Ferrario, F., Beck, M. W., Storlazzi, C. D., Micheli, F., Shepard, C. C., & Airoldi, L. (2014). The effectiveness of coral reefs for coastal hazard risk reduction and adaptation. *Nature Communications*, 5(1), 3794. https://doi.org/10.1038/ncomms4794
3. Costanza, R., de Groot, R., Sutton, P., van der Ploeg, S., Anderson, S. J., Kubiszewski, I., Farber, S., & Turner, R. K. (2014). Changes in the global value of ecosystem services. *Global Environmental Change*, 26, 152–158. https://doi.org/10.1016/j.gloenvcha.2014.04.002
4. LaJeunesse, T. C., Parkinson, J. E., Gabrielson, P. W., Jeong, H. J., Reimer, J. D., Voolstra, C. R., & Santos, S. R. (2018). Systematic revision of Symbiodiniaceae highlights the antiquity and diversity of coral endosymbionts. *Current Biology*, 28(16), 2570–2580.e6. https://doi.org/10.1016/j.cub.2018.07.008
5. Hughes, T. P., et al. (2017). Global warming and recurrent mass bleaching of corals. *Nature*, 543(7645), 373–377. https://doi.org/10.1038/nature21707
6. Bayraktarov, E., Saunders, M. I., Abdullah, S., Mills, M., Beher, J., Possingham, H. P., Mumby, P. J., & Lovelock, C. E. (2016). The cost and feasibility of marine coastal restoration. *Ecological Applications*, 26(4), 1055–1074. https://doi.org/10.1890/15-1077
7. Boström-Einarsson, L., et al. (2020). Coral restoration – A systematic review of current methods, successes, failures and future directions. *PLOS ONE*, 15(1), e0226631. https://doi.org/10.1371/journal.pone.0226631
8. Anthony, K. R. N., et al. (2020). Interventions to help coral reefs under global change—A complex decision challenge. *PLOS ONE*, 15(8), e0236399. https://doi.org/10.1371/journal.pone.0236399
9. van Hooidonk, R., Maynard, J., Tamelander, J., Gove, J., Ahmadia, G., Raymundo, L., Williams, G., Heron, S. F., & Planes, S. (2016). Local-scale projections of coral reef futures and implications of the Paris Agreement. *Scientific Reports*, 6(1), 39666. https://doi.org/10.1038/srep39666
10. Malczewski, J. (2006). GIS-based multicriteria decision analysis: A survey of the literature. *International Journal of Geographical Information Science*, 20(7), 703–726. https://doi.org/10.1080/13658810600661508
11. Liu, G., et al. (2014). Reef-scale thermal stress monitoring of coral ecosystems: New 5-km global products from NOAA Coral Reef Watch. *Remote Sensing*, 6(11), 11579–11606. https://doi.org/10.3390/rs61111579
12. Eyring, V., Bony, S., Meehl, G. A., Senior, C. A., Stevens, B., Stouffer, R. J., & Taylor, K. E. (2016). Overview of the Coupled Model Intercomparison Project Phase 6 (CMIP6) experimental design and organization. *Geoscientific Model Development*, 9(5), 1937–1958. https://doi.org/10.5194/gmd-9-1937-2016
13. Kenyon, T. M., Doropoulos, C., Wolfe, K., Webb, G. E., Dove, S., Harris, D., & Mumby, P. J. (2023). Coral rubble dynamics in the Anthropocene and implications for reef recovery. *Limnology and Oceanography*, 68(1), 110–147. https://doi.org/10.1002/lno.12254
14. Ostrander, C. E., McManus, M. A., DeCarlo, E. H., & Mackenzie, F. T. (2008). Temporal and spatial variability of freshwater plumes in a semienclosed estuarine–bay system. *Estuaries and Coasts*, 31(1), 192–203. https://doi.org/10.1007/s12237-007-9001-z
15. Erftemeijer, P. L. A., Riegl, B., Hoeksema, B. W., & Todd, P. A. (2012). Environmental impacts of dredging and other sediment disturbances on corals: A review. *Marine Pollution Bulletin*, 64(9), 1737–1765. https://doi.org/10.1016/j.marpolbul.2012.05.008
16. Lowe, R. J., Falter, J. L., Monismith, S. G., & Atkinson, M. J. (2009). Wave-driven circulation of a coastal reef–lagoon system. *Journal of Physical Oceanography*, 39(4), 873–893. https://doi.org/10.1175/2008JPO3958.1
17. Saaty, T. L. (1980). *The analytic hierarchy process: Planning, priority setting, resource allocation*. McGraw-Hill.
18. Levy, N., Berman, O., Yuval, M., Loya, Y., Treibitz, T., Tarazi, E., & Levy, O. (2022). Emerging 3D technologies for future reformation of coral reefs: Enhancing biodiversity using biomimetic structures based on designs by nature. *Science of the Total Environment*, 830, 154749. https://doi.org/10.1016/j.scitotenv.2022.154749
19. Roepke, L. K., Brefeld, D., Soltmann, U., Randall, C. J., Negri, A. P., & Kunzmann, A. (2022). Antifouling coatings can reduce algal growth while preserving coral settlement. *Scientific Reports*, 12(1), 15935. https://doi.org/10.1038/s41598-022-19997-6
20. Baums, I. B., et al. (2019). Considerations for maximizing the adaptive potential of restored coral populations in the western Atlantic. *Ecological Applications*, 29(8), e01978. https://doi.org/10.1002/eap.1978
21. Finelli, C. M., Helmuth, B. S. T., Pentcheff, N. D., & Wethey, D. S. (2006). Water flow influences oxygen transport and photosynthetic efficiency in corals. *Coral Reefs*, 25(1), 47–57. https://doi.org/10.1007/s00338-005-0055-8
22. Barott, K. L., et al. (2021). Coral bleaching response is unaltered following acclimatization to reefs with distinct environmental conditions. *Proceedings of the National Academy of Sciences*, 118(22), e2025435118. https://doi.org/10.1073/pnas.2025435118
23. Gove, J. M., et al. (2023). Coral reefs benefit from reduced land–sea impacts under ocean warming. *Nature*, 621(7979), 536–542. https://doi.org/10.1038/s41586-023-06394-w
24. Shore-Maggio, A., Aeby, G. S., & Callahan, S. M. (2018). Influence of salinity and sedimentation on *Vibrio* infection of the Hawaiian coral *Montipora capitata*. *Diseases of Aquatic Organisms*, 128(1), 63–71. https://doi.org/10.3354/dao03213
25. Good, A. M., Epps, A., Coberly, M., Rodgers, K. S., Prouty, N. G., Storlazzi, C. D., & Bahr, K. D. (2025). Impact of warming and suspended terrigenous sediment on the Hawaiian reef coral *Montipora capitata*. *Coral Reefs*, 44(6), 2065–2081. https://doi.org/10.1007/s00338-025-02752-4
26. Caruso, C., Rocha de Souza, M., Ruiz-Jones, L., Conetta, D., Hancock, J., Hobbs, C., Kahkejian, V., Kitchen, R., Marin, C., Monismith, S., Madin, J., Gates, R. D., & Drury, C. (2022). Genetic patterns in *Montipora capitata* across an environmental mosaic in Kāneʻohe Bay, Oʻahu, Hawaiʻi. *Molecular Ecology*, 31(20), 5201–5213. https://doi.org/10.1111/mec.16655

</details>

<details>
<summary><strong>Full Capstone Manuscript Reference List (68 Alphabetical Citations — Click to Expand)</strong></summary>

- Anthony, K., Bay, L. K., Costanza, R., Firn, J., Gunn, J., Harrison, P., Heyward, A., Lundgren, P., Mead, D., Moore, T., Mumby, P. J., Van Oppen, M. J. H., Robertson, J., Runge, M. C., Suggett, D. J., Schaffelke, B., Wachenfeld, D., & Walshe, T. (2017). New interventions are needed to save coral reefs. *Nature Ecology & Evolution*, 1(10), 1420–1422. https://doi.org/10.1038/s41559-017-0313-5
- Anthony, K. R. N., Helmstedt, K. J., Bay, L. K., Fidelman, P., Hussey, K. E., Lundgren, P., Mead, D., McLeod, I. M., Mumby, P. J., Newlands, M., Schaffelke, B., Wilson, K. A., & Hardisty, P. E. (2020). Interventions to help coral reefs under global change—A complex decision challenge. *PLOS ONE*, 15(8), e0236399. https://doi.org/10.1371/journal.pone.0236399
- Ashey, J., McKelvie, H., Freeman, J., Shpilker, P., Zane, L. H., Becker, D. M., Cowen, L., Richmond, R. H., Paul, V. J., Seneca, F. O., & Putnam, H. M. (2024). Characterizing transcriptomic responses to sediment stress across location and morphology in reef-building corals. *PeerJ*, 12, e16654. https://doi.org/10.7717/peerj.16654
- Bahr, K. D., Jokiel, P. L., & Toonen, R. J. (2015). The unnatural history of Kāneʻohe Bay: Coral reef resilience in the face of centuries of anthropogenic impacts. *PeerJ*, 3, e950. https://doi.org/10.7717/peerj.950
- Barott, K. L., Huffmyer, A. S., Davidson, J. M., Lenz, E. A., Matsuda, S. B., Hancock, J. R., Innis, T., Drury, C., Putnam, H. M., & Gates, R. D. (2021). Coral bleaching response is unaltered following acclimatization to reefs with distinct environmental conditions. *Proceedings of the National Academy of Sciences*, 118(22), e2025435118. https://doi.org/10.1073/pnas.2025435118
- Baums, I. B., Baker, A. C., Davies, S. W., Grottoli, A. G., Kenkel, C. D., Kitchen, S. A., Kuffner, I. B., LaJeunesse, T. C., Matz, M. V., Miller, M. W., Parkinson, J. E., & Shantz, A. A. (2019). Considerations for maximizing the adaptive potential of restored coral populations in the western Atlantic. *Ecological Applications*, 29(8), e01978. https://doi.org/10.1002/eap.1978
- Bayraktarov, E., Saunders, M. I., Abdullah, S., Mills, M., Beher, J., Possingham, H. P., Mumby, P. J., & Lovelock, C. E. (2016). The cost and feasibility of marine coastal restoration. *Ecological Applications*, 26(4), 1055–1074. https://doi.org/10.1890/15-1077
- Boström-Einarsson, L., Babcock, R. C., Bayraktarov, E., Ceccarelli, D., Cook, N., Ferse, S. C. A., Hancock, B., Harrison, P., Hein, M., Shaver, E., Smith, A., Suggett, D., Stewart-Sinclair, P. J., Vardi, T., & McLeod, I. M. (2020). Coral restoration – A systematic review of current methods, successes, failures and future directions. *PLOS ONE*, 15(1), e0226631. https://doi.org/10.1371/journal.pone.0226631
- Brown, K. T., & Barott, K. L. (2022). The costs and benefits of environmental memory for reef-building corals coping with recurring marine heatwaves. *Integrative and Comparative Biology*, 62(6), 1748–1755. https://doi.org/10.1093/icb/icac074
- Brown, K. T., Lenz, E. A., Glass, B. H., Kruse, E., McClintock, R., Drury, C., Nelson, C. E., Putnam, H. M., & Barott, K. L. (2023). Divergent bleaching and recovery trajectories in reef-building corals following a decade of successive marine heatwaves. *Proceedings of the National Academy of Sciences*, 120(52), e2312104120. https://doi.org/10.1073/pnas.2312104120
- Burdett, H. L., Albright, R., Foster, G. L., Mass, T., Page, T. M., Rinkevich, B., Schoepf, V., Silverman, J., & Kamenos, N. A. (2024). Including environmental and climatic considerations for sustainable coral reef restoration. *PLOS Biology*, 22(3), e3002542. https://doi.org/10.1371/journal.pbio.3002542
- Camp, E. F., Schoepf, V., Mumby, P. J., Hardtke, L. A., Rodolfo-Metalpa, R., Smith, D. J., & Suggett, D. J. (2018). The future of coral reefs subject to rapid climate change: Lessons from natural extreme environments. *Frontiers in Marine Science*, 5, 4. https://doi.org/10.3389/fmars.2018.00004
- Carlson, R. R., Foo, S. A., & Asner, G. P. (2019). Land use impacts on coral reef health: A ridge-to-reef perspective. *Frontiers in Marine Science*, 6, 562. https://doi.org/10.3389/fmars.2019.00562
- Caruso, C., Rocha De Souza, M., Ruiz-Jones, L., Conetta, D., Hancock, J., Hobbs, C., Kahkejian, V., Kitchen, R., Marin, C., Monismith, S., Madin, J., Gates, R., & Drury, C. (2022). Genetic patterns in *Montipora capitata* across an environmental mosaic in Kāneʻohe Bay, Oʻahu, Hawaiʻi. *Molecular Ecology*, 31(20), 5201–5213. https://doi.org/10.1111/mec.16655
- Ceccarelli, D. M., McLeod, I. M., Boström-Einarsson, L., Bryan, S. E., Chartrand, K. M., Emslie, M. J., Gibbs, M. T., Gonzalez Rivero, M., Hein, M. Y., Heyward, A., Kenyon, T. M., Lewis, B. M., Mattocks, N., Newlands, M., Schläppy, M.-L., Suggett, D. J., & Bay, L. K. (2020). Substrate stabilisation and small structures in coral restoration: State of knowledge, and considerations for management and implementation. *PLOS ONE*, 15(10), e0240846. https://doi.org/10.1371/journal.pone.0240846
- Costanza, R., De Groot, R., Sutton, P., Van Der Ploeg, S., Anderson, S. J., Kubiszewski, I., Farber, S., & Turner, R. K. (2014). Changes in the global value of ecosystem services. *Global Environmental Change*, 26, 152–158. https://doi.org/10.1016/j.gloenvcha.2014.04.002
- Cunning, R., Ritson-Williams, R., & Gates, R. (2016). Patterns of bleaching and recovery of *Montipora capitata* in Kāneʻohe Bay, Hawaiʻi, USA. *Marine Ecology Progress Series*, 551, 131–139. https://doi.org/10.3354/meps11733
- dela Cruz, D. W., & Harrison, P. L. (2017). Enhanced larval supply and recruitment can replenish reef corals on degraded reefs. *Scientific Reports*, 7(1), 13985. https://doi.org/10.1038/s41598-017-14546-y
- Dias, J. P., Castro, A., Félix, M. J., & Brandão, F. (2026). Innovative design strategies for sustainable coral reef restoration in the Anthropocene. *The Design Journal*, 29(4), 1149–1169. https://doi.org/10.1080/14606925.2026.2680212
- Donovan, M. K., Adam, T. C., Shantz, A. A., Speare, K. E., Munsterman, K. S., Rice, M. M., Schmitt, R. J., Holbrook, S. J., & Burkepile, D. E. (2020). Nitrogen pollution interacts with heat stress to increase coral bleaching across the seascape. *Proceedings of the National Academy of Sciences*, 117(10), 5351–5357. https://doi.org/10.1073/pnas.1915395117
- Erftemeijer, P. L. A., Riegl, B., Hoeksema, B. W., & Todd, P. A. (2012). Environmental impacts of dredging and other sediment disturbances on corals: A review. *Marine Pollution Bulletin*, 64(9), 1737–1765. https://doi.org/10.1016/j.marpolbul.2012.05.008
- Eyring, V., Bony, S., Meehl, G. A., Senior, C. A., Stevens, B., Stouffer, R. J., & Taylor, K. E. (2016). Overview of the Coupled Model Intercomparison Project Phase 6 (CMIP6) experimental design and organization. *Geoscientific Model Development*, 9(5), 1937–1958. https://doi.org/10.5194/gmd-9-1937-2016
- Ferrario, F., Beck, M. W., Storlazzi, C. D., Micheli, F., Shepard, C. C., & Airoldi, L. (2014). The effectiveness of coral reefs for coastal hazard risk reduction and adaptation. *Nature Communications*, 5(1), 3794. https://doi.org/10.1038/ncomms4794
- Finelli, C. M., Helmuth, B. S. T., Pentcheff, N. D., & Wethey, D. S. (2006). Water flow influences oxygen transport and photosynthetic efficiency in corals. *Coral Reefs*, 25(1), 47–57. https://doi.org/10.1007/s00338-005-0055-8
- Foo, S. A., & Asner, G. P. (2019). Scaling up coral reef restoration using remote sensing technology. *Frontiers in Marine Science*, 6, 79. https://doi.org/10.3389/fmars.2019.00079
- Good, A. M., Epps, A., Coberly, M., Rodgers, K. S., Prouty, N. G., Storlazzi, C. D., & Bahr, K. D. (2025). Impact of warming and suspended terrigenous sediment on the Hawaiian reef coral *Montipora capitata*. *Coral Reefs*, 44(6), 2065–2081. https://doi.org/10.1007/s00338-025-02752-4
- Gove, J. M., Williams, G. J., Lecky, J., Brown, E., Conklin, E., Counsell, C., Davis, G., Donovan, M. K., Falinski, K., Kramer, L., Kozar, K., Li, N., Maynard, J. A., McCutcheon, A., McKenna, S. A., Neilson, B. J., Safaie, A., Teague, C., Whittier, R., & Asner, G. P. (2023). Coral reefs benefit from reduced land–sea impacts under ocean warming. *Nature*, 621(7979), 536–542. https://doi.org/10.1038/s41586-023-06394-w
- Grottoli, A. G., Rodrigues, L. J., & Palardy, J. E. (2006). Heterotrophic plasticity and resilience in bleached corals. *Nature*, 440(7088), 1186–1189. https://doi.org/10.1038/nature04565
- Guest, J. R., Baria, M. V., Gomez, E. D., Heyward, A. J., & Edwards, A. J. (2014). Closing the circle: Is it feasible to rehabilitate reefs with sexually propagated corals? *Coral Reefs*, 33(1), 45–55. https://doi.org/10.1007/s00338-013-1114-1
- Hackerott, S., Martell, H. A., & Eirin-Lopez, J. M. (2021). Coral environmental memory: Causes, mechanisms, and consequences for future reefs. *Trends in Ecology & Evolution*, 36(11), 1011–1023. https://doi.org/10.1016/j.tree.2021.06.014
- Hagedorn, M., Page, C. A., O’Neil, K. L., Flores, D. M., Tichy, L., Conn, T., Chamberland, V. F., Lager, C., Zuchowicz, N., Lohr, K., Blackburn, H., Vardi, T., Moore, J., Moore, T., Baums, I. B., Vermeij, M. J. A., & Marhaver, K. L. (2021). Assisted gene flow using cryopreserved sperm in critically endangered coral. *Proceedings of the National Academy of Sciences*, 118(38), e2110559118. https://doi.org/10.1073/pnas.2110559118
- Hoyer, S., & Hamman, J. (2017). xarray: N-D labeled arrays and datasets in Python. *Journal of Open Research Software*, 5(1), 10. https://doi.org/10.5334/jors.148
- Hughes, T. P., Kerry, J. T., Álvarez-Noriega, M., Álvarez-Romero, J. G., Anderson, K. D., Baird, A. H., Babcock, R. C., Beger, M., Bellwood, D. R., Berkelmans, R., Bridge, T. C., Butler, I. R., Byrne, M., Cantin, N. E., Comeau, S., Connolly, S. R., Cumming, G. S., Dalton, S. J., Diaz-Pulido, G., … Wilson, S. K. (2017). Global warming and recurrent mass bleaching of corals. *Nature*, 543(7645), 373–377. https://doi.org/10.1038/nature21707
- Hughes, T. P., Kerry, J. T., Connolly, S. R., Baird, A. H., Eakin, C. M., Heron, S. F., Hoey, A. S., Hoogenboom, M. O., Jacobson, M., Liu, G., Pratchett, M. S., Skirving, W., & Torda, G. (2019). Ecological memory modifies the cumulative impact of recurrent climate extremes. *Nature Climate Change*, 9(1), 40–43. https://doi.org/10.1038/s41558-018-0351-2
- Hunter, C. L., & Evans, C. W. (1995). Coral reefs in Kāneʻohe Bay, Hawaii: Two centuries of western influence and two decades of data. *Bulletin of Marine Science*, 57(2), 501–515.
- Jones, K. G., & Barott, K. L. (2025). Evidence of rare occurrences of the Phoenix effect in the Hawaiian corals *Porites compressa* and *Montipora capitata* following mortality induced by a marine heatwave. *PeerJ*, 13, e19225. https://doi.org/10.7717/peerj.19225
- Jury, C., Thomas, F., Atkinson, M., & Toonen, R. (2013). Buffer capacity, ecosystem feedbacks, and seawater chemistry under global change. *Water*, 5(3), 1303–1325. https://doi.org/10.3390/w5031303
- Kenyon, T. M., Doropoulos, C., Wolfe, K., Webb, G. E., Dove, S., Harris, D., & Mumby, P. J. (2023). Coral rubble dynamics in the Anthropocene and implications for reef recovery. *Limnology and Oceanography*, 68(1), 110–147. https://doi.org/10.1002/lno.12254
- Kittinger, J. N., Pandolfi, J. M., Blodgett, J. H., Hunt, T. L., Jiang, H., Maly, K., McClenachan, L. E., Schultz, J. K., & Wilcox, B. A. (2011). Historical reconstruction reveals recovery in Hawaiian coral reefs. *PLoS ONE*, 6(10), e25460. https://doi.org/10.1371/journal.pone.0025460
- Kleypas, J., Allemand, D., Anthony, K., Baker, A. C., Beck, M. W., Hale, L. Z., Hilmi, N., Hoegh-Guldberg, O., Hughes, T., Kaufman, L., Kayanne, H., Magnan, A. K., Mcleod, E., Mumby, P., Palumbi, S., Richmond, R. H., Rinkevich, B., Steneck, R. S., Voolstra, C. R., … Gattuso, J.-P. (2021). Designing a blueprint for coral reef survival. *Biological Conservation*, 257, 109107. https://doi.org/10.1016/j.biocon.2021.109107
- Kline, D., Kuntz, N., Breitbart, M., Knowlton, N., & Rohwer, F. (2006). Role of elevated organic carbon levels and microbial activity in coral mortality. *Marine Ecology Progress Series*, 314, 119–125. https://doi.org/10.3354/meps314119
- Knowlton, N., Corcoran, E., Felis, T., Ferse, S., De Goeij, J., Grottoli, A., Harding, S., Kleypas, J., Mayfield, A., Miller, M., Obura, D., Osuka, K., Peixoto, R., Randall, C., Voolstra, C., Wells, S., & Wild, C. (2021). Rebuilding Coral Reefs: A Decadal Grand Challenge. International Coral Reef Society and Future Earth Coasts. https://doi.org/10.53642/NRKY9386
- Ladd, M. C., Miller, M. W., Hunt, J. H., Sharp, W. C., & Burkepile, D. E. (2018). Harnessing ecological processes to facilitate coral restoration. *Frontiers in Ecology and the Environment*, 16(4), 239–247. https://doi.org/10.1002/fee.1792
- LaJeunesse, T. C., Parkinson, J. E., Gabrielson, P. W., Jeong, H. J., Reimer, J. D., Voolstra, C. R., & Santos, S. R. (2018). Systematic revision of Symbiodiniaceae highlights the antiquity and diversity of coral endosymbionts. *Current Biology*, 28(16), 2570–2580.e6. https://doi.org/10.1016/j.cub.2018.07.008
- Levy, N., Berman, O., Yuval, M., Loya, Y., Treibitz, T., Tarazi, E., & Levy, O. (2022). Emerging 3D technologies for future reformation of coral reefs: Enhancing biodiversity using biomimetic structures based on designs by nature. *Science of the Total Environment*, 830, 154749. https://doi.org/10.1016/j.scitotenv.2022.154749
- Liu, G., Heron, S., Eakin, C., Muller-Karger, F., Vega-Rodriguez, M., Guild, L., De La Cour, J., Geiger, E., Skirving, W., Burgess, T., Strong, A., Harris, A., Maturi, E., Ignatov, A., Sapper, J., Li, J., & Lynds, S. (2014). Reef-scale thermal stress monitoring of coral ecosystems: New 5-km global products from NOAA Coral Reef Watch. *Remote Sensing*, 6(11), 11579–11606. https://doi.org/10.3390/rs61111579
- Lowe, R. J., Falter, J. L., Monismith, S. G., & Atkinson, M. J. (2009). Wave-driven circulation of a coastal reef–lagoon system. *Journal of Physical Oceanography*, 39(4), 873–893. https://doi.org/10.1175/2008JPO3958.1
- Madin, J. S., McWilliam, M., Quigley, K., Bay, L. K., Bellwood, D., Doropoulos, C., Fernandes, L., Harrison, P., Hoey, A. S., Mumby, P. J., Ortiz, J. C., Richards, Z. T., Riginos, C., Schiettekatte, N. M. D., Suggett, D. J., & Van Oppen, M. J. H. (2023). Selecting coral species for reef restoration. *Journal of Applied Ecology*, 60(8), 1537–1544. https://doi.org/10.1111/1365-2664.14447
- Malczewski, J. (2006). GIS-based multicriteria decision analysis: A survey of the literature. *International Journal of Geographical Information Science*, 20(7), 703–726. https://doi.org/10.1080/13658810600661508
- McCook, L., Jompa, J., & Diaz-Pulido, G. (2001). Competition between corals and algae on coral reefs: A review of evidence and mechanisms. *Coral Reefs*, 19(4), 400–417. https://doi.org/10.1007/s003380000129
- Neilson, B. J., Wall, C. B., Mancini, F. T., & Gewecke, C. A. (2018). Herbivore biocontrol and manual removal successfully reduce invasive macroalgae on coral reefs. *PeerJ*, 6, e5332. https://doi.org/10.7717/peerj.5332
- Ostrander, C. E., McManus, M. A., DeCarlo, E. H., & Mackenzie, F. T. (2008). Temporal and spatial variability of freshwater plumes in a semienclosed estuarine–bay system. *Estuaries and Coasts*, 31(1), 192–203. https://doi.org/10.1007/s12237-007-9001-z
- Peixoto, R. S., Sweet, M., Villela, H. D. M., Cardoso, P., Thomas, T., Voolstra, C. R., Høj, L., & Bourne, D. G. (2021). Coral probiotics: Premise, promise, prospects. *Annual Review of Animal Biosciences*, 9(1), 265–288. https://doi.org/10.1146/annurev-animal-090120-115444
- Perry, C. T., Alvarez-Filip, L., Graham, N. A. J., Mumby, P. J., Wilson, S. K., Kench, P. S., Manzello, D. P., Morgan, K. M., Slangen, A. B. A., Thomson, D. P., Januchowski-Hartley, F., Smithers, S. G., Steneck, R. S., Carlton, R., Edinger, E. N., Enochs, I. C., Estrada-Saldívar, N., Haywood, M. D. E., Kolodziej, G., … Macdonald, C. (2018). Loss of coral reef growth capacity to track future increases in sea level. *Nature*, 558(7710), 396–400. https://doi.org/10.1038/s41586-018-0194-z
- Precoda, K., Allen, A. P., Grant, L., & Madin, J. S. (2017). Using traits to assess nontransitivity of interactions among coral species. *The American Naturalist*, 190(3), 420–429. https://doi.org/10.1086/692758
- Randall, C., Negri, A., Quigley, K., Foster, T., Ricardo, G., Webster, N., Bay, L., Harrison, P., Babcock, R., & Heyward, A. (2020). Sexual production of corals for reef restoration in the Anthropocene. *Marine Ecology Progress Series*, 635, 203–232. https://doi.org/10.3354/meps13206
- Rinkevich, B. (1995). Restoration strategies for coral reefs damaged by recreational activities: The use of sexual and asexual recruits. *Restoration Ecology*, 3(4), 241–251. https://doi.org/10.1111/j.1526-100X.1995.tb00091.x
- Roepke, L. K., Brefeld, D., Soltmann, U., Randall, C. J., Negri, A. P., & Kunzmann, A. (2022). Antifouling coatings can reduce algal growth while preserving coral settlement. *Scientific Reports*, 12(1), 15935. https://doi.org/10.1038/s41598-022-19997-6
- Rohwer, F., Seguritan, V., Azam, F., & Knowlton, N. (2002). Diversity and distribution of coral-associated bacteria. *Marine Ecology Progress Series*, 243, 1–10. https://doi.org/10.3354/meps243001
- Saaty, T. L. (1980). *The analytic hierarchy process: Planning, priority setting, resource allocation*. McGraw-Hill.
- Shore-Maggio, A., Aeby, G. S., & Callahan, S. M. (2018). Influence of salinity and sedimentation on *Vibrio* infection of the Hawaiian coral *Montipora capitata*. *Diseases of Aquatic Organisms*, 128(1), 63–71. https://doi.org/10.3354/dao03213
- Stimson, J. (2015). Long-term record of nutrient concentrations in Kāneʻohe Bay, Oʻahu, Hawaiʻi, and its relevance to onset and end of a phase shift involving an indigenous alga, *Dictyosphaeria cavernosa*. *Pacific Science*, 69(3), 319–339. https://doi.org/10.2984/69.3.3
- Storlazzi, C. D., Reguero, B. G., Cole, A. D., Lowe, E., Shope, J. B., Gibbs, A. E., Nickel, B. A., McCall, R. T., van Dongeren, A. R., & Beck, M. W. (2019). *Rigorously valuing the role of U.S. coral reefs in coastal hazard risk reduction* (Open-File Report 2019–1027). U.S. Geological Survey. https://doi.org/10.3133/ofr20191027
- Sully, S., Burkepile, D. E., Donovan, M. K., Hodgson, G., & Van Woesik, R. (2019). A global analysis of coral bleaching over the past two decades. *Nature Communications*, 10(1), 1264. https://doi.org/10.1038/s41467-019-09238-2
- van Hooidonk, R., Maynard, J., Tamelander, J., Gove, J., Ahmadia, G., Raymundo, L., Williams, G., Heron, S. F., & Planes, S. (2016). Local-scale projections of coral reef futures and implications of the Paris Agreement. *Scientific Reports*, 6(1), 39666. https://doi.org/10.1038/srep39666
- van Oppen, M. J. H., Oliver, J. K., Putnam, H. M., & Gates, R. D. (2015). Building coral reef resilience through assisted evolution. *Proceedings of the National Academy of Sciences*, 112(8), 2307–2313. https://doi.org/10.1073/pnas.1422301112
- Wiedenmann, J., D’Angelo, C., Smith, E. G., Hunt, A. N., Legiret, F.-E., Postle, A. D., & Achterberg, E. P. (2013). Nutrient enrichment can increase the susceptibility of reef corals to bleaching. *Nature Climate Change*, 3(2), 160–164. https://doi.org/10.1038/nclimate1661
- Winter, K. B., Beamer, K., Vaughan, M. B., Friedlander, A. M., Kido, M. H., Whitehead, A. N., Akutagawa, M. K. H., Kurashima, N., Lucas, M. P., & Nyberg, B. (2018). The Moku System: Managing biocultural resources for abundance within social-ecological regions in Hawaiʻi. *Sustainability*, 10(10), 3554. https://doi.org/10.3390/su10103554

</details>
