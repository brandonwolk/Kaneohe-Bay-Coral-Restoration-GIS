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
21. Glass, B. H., & Barott, K. L. (2025). Hypoxia threatens coral and sea anemone early life stages. *Limnology and Oceanography*, 70(3), 684–699. https://doi.org/10.1002/lno.12798
22. Barott, K. L., et al. (2021). Coral bleaching response is unaltered following acclimatization to reefs with distinct environmental conditions. *Proceedings of the National Academy of Sciences*, 118(22), e2025435118. https://doi.org/10.1073/pnas.2025435118
23. Gove, J. M., et al. (2023). Coral reefs benefit from reduced land–sea impacts under ocean warming. *Nature*, 621(7979), 536–542. https://doi.org/10.1038/s41586-023-06394-w
24. Shore-Maggio, A., Aeby, G. S., & Callahan, S. M. (2018). Influence of salinity and sedimentation on *Vibrio* infection of the Hawaiian coral *Montipora capitata*. *Diseases of Aquatic Organisms*, 128(1), 63–71. https://doi.org/10.3354/dao03213
25. Good, A. M., Epps, A., Coberly, M., Rodgers, K. S., Prouty, N. G., Storlazzi, C. D., & Bahr, K. D. (2025). Impact of warming and suspended terrigenous sediment on the Hawaiian reef coral *Montipora capitata*. *Coral Reefs*, 44(6), 2065–2081. https://doi.org/10.1007/s00338-025-02752-4
26. Caruso, C., Rocha de Souza, M., Ruiz-Jones, L., Conetta, D., Hancock, J., Hobbs, C., Kahkejian, V., Kitchen, R., Marin, C., Monismith, S., Madin, J., Gates, R. D., & Drury, C. (2022). Genetic patterns in *Montipora capitata* across an environmental mosaic in Kāneʻohe Bay, Oʻahu, Hawaiʻi. *Molecular Ecology*, 31(20), 5201–5213. https://doi.org/10.1111/mec.16655

</details>

<details>
<summary><strong>Full Capstone Manuscript Reference List (69 Alphabetical Citations — Click to Expand)</strong></summary>

* Anthony, K., Bay, L. K., Costanza, R., Firn, J., Gunn, J., Harrison, P., Heyward, A., Lundgren, P., Mead, D., Moore, T., Mumby, P. J., Van Oppen, M. J. H., Robertson, J., Runge, M. C., Suggett, D. J., Schaffelke, B., Wachenfeld, D., & Walshe, T. (2017). New interventions are needed to save coral reefs. *Nature Ecology & Evolution*, 1(10), 1420–1422. https://doi.org/10.1038/s41559-017-0313-5
* Anthony, K. R. N., Helmstedt, K. J., Bay, L. K., Fidelman, P., Hussey, K. E., Lundgren, P., Mead, D., McLeod, I. M., Mumby, P. J., Newlands, M., Schaffelke, B., Wilson, K. A., & Hardisty, P. E. (2020). Interventions to help coral reefs under global change—A complex decision challenge. *PLOS ONE*, 15(8), e0236399. https://doi.org/10.1371/journal.pone.0236399
* Ashey, J., McKelvie, H., Freeman, J., Shpilker, P., Zane, L. H., Becker, D. M., Cowen, L., Richmond, R. H., Paul, V. J., Seneca, F. O., & Putnam, H. M. (2024). Characterizing transcriptomic responses to sediment stress across location and morphology in reef-building corals. *PeerJ*, 12, e16654. https://doi.org/10.7717/peerj.16654
* Bahr, K. D., Jokiel, P. L., & Toonen, R. J. (2015). The unnatural history of Kāneʻohe Bay: Coral reef resilience in the face of centuries of anthropogenic impacts. *PeerJ*, 3, e950. https://doi.org/10.7717/peerj.950
* Barott, K. L., Huffmyer, A. S., Davidson, J. M., Lenz, E. A., Matsuda, S. B., Hancock, J. R., Innis, T., Drury, C., Putnam, H. M., & Gates, R. D. (2021). Coral bleaching response is unaltered following acclimatization to reefs with distinct environmental conditions. *Proceedings of the National Academy of Sciences*, 118(22), e2025435118. https://doi.org/10.1073/pnas.2025435118
* Baums, I. B., Baker, A. C., Davies, S. W., Grottoli, A. G., Kenkel, C. D., Kitchen, S. A., Kuffner, I. B., LaJeunesse, T. C., Matz, M. V., Miller, M. W., Parkinson, J. E., & Shantz, A. A. (2019). Considerations for maximizing the adaptive potential of restored coral populations in the western Atlantic. *Ecological Applications*, 29(8), e01978. https://doi.org/10.1002/eap.1978
* Bayraktarov, E., Saunders, M. I., Abdullah, S., Mills, M., Beher, J., Possingham, H. P., Mumby, P. J., & Lovelock, C. E. (2016). The cost and feasibility of marine coastal restoration. *Ecological Applications*, 26(4), 1055–1074. https://doi.org/10.1890/15-1077
* Boström-Einarsson, L., Babcock, R. C., Bayraktarov, E., Ceccarelli, D., Cook, N., Ferse, S. C. A., Hancock, B., Harrison, P., Hein, M., Shaver, E., Smith, A., Suggett, D., Stewart-Sinclair, P. J., Vardi, T., & McLeod, I. M. (2020). Coral restoration – A systematic review of current methods, successes, failures and future directions. *PLOS ONE*, 15(1), e0226631. https://doi.org/10.1371/journal.pone.0226631
* Brown, K. T., & Barott, K. L. (2022). The costs and benefits of environmental memory for reef-building corals coping with recurring marine heatwaves. *Integrative and Comparative Biology*, 62(6), 1748–1755. https://doi.org/10.1093/icb/icac074
* Brown, K. T., Lenz, E. A., Glass, B. H., Kruse, E., McClintock, R., Drury, C., Nelson, C. E., Putnam, H. M., & Barott, K. L. (2023). Divergent bleaching and recovery trajectories in reef-building corals following a decade of successive marine heatwaves. *Proceedings of the National Academy of Sciences*, 120(52), e2312104120. https://doi.org/10.1073/pnas.2312104120
* Burdett, H. L., Albright, R., Foster, G. L., Mass, T., Page, T. M., Rinkevich, B., Schoepf, V., Silverman, J., & Kamenos, N. A. (2024). Including environmental and climatic considerations for sustainable coral reef restoration. *PLOS Biology*, 22(3), e3002542. https://doi.org/10.1371/journal.pbio.3002542
* Camp, E. F., Schoepf, V., Mumby, P. J., Hardtke, L. A., Rodolfo-Metalpa, R., Smith, D. J., & Suggett, D. J. (2018). The future of coral reefs subject to rapid climate change: Lessons from natural extreme environments. *Frontiers in Marine Science*, 5, 4. https://doi.org/10.3389/fmars.2018.00004
* Carlson, R. R., Foo, S. A., & Asner, G. P. (2019). Land use impacts on coral reef health: A ridge-to-reef perspective. *Frontiers in Marine Science*, 6, 562. https://doi.org/10.3389/fmars.2019.00562
* Caruso, C., Hughes, K., & Drury, C. (2021). Selecting heat-tolerant corals for proactive reef restoration. *Frontiers in Marine Science*, 8, 632027. https://doi.org/10.3389/fmars.2021.632027
* Caruso, C., Rocha De Souza, M., Ruiz-Jones, L., Conetta, D., Hancock, J., Hobbs, C., Kahkejian, V., Kitchen, R., Marin, C., Monismith, S., Madin, J., Gates, R., & Drury, C. (2022). Genetic patterns in *Montipora capitata* across an environmental mosaic in Kāneʻohe Bay, Oʻahu, Hawaiʻi. *Molecular Ecology*, 31(20), 5201–5213.
