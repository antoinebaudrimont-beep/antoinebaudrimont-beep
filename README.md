# Antoine Baudrimont, PhD

**Data Analytics · Data Management · Scientific Computing**

<p align="center">
  <img src="assets/banner-science-meets-data-transparent.webp" alt="Science meets data: cellular microscopy motifs transition into a structured data matrix and network." width="780">
</p>

<p align="center">
  <strong><a href="https://antoinebaudrimont-beep.github.io/">Professional Portfolio · English · Deutsch · Français</a></strong>
</p>

**[SQL report (PDF)](https://github.com/antoinebaudrimont-beep/nyc-taxi-sql-analysis/blob/main/docs/NYC_Yellow_Taxi_Mobility_2024.pdf) · [Power BI report (PDF)](https://github.com/antoinebaudrimont-beep/retail-performance-analysis/blob/main/reports/Retail_Performance_Report.pdf) · [Python benchmark](https://github.com/antoinebaudrimont-beep/microscopy-infrastructure-synthetic/blob/main/docs/stage_6c_review.md)**

Scientist and data analyst with a background in molecular biology, quantitative research and computational analysis.

I develop reproducible analytical workflows that transform complex datasets into reliable, interpretable results. My experience spans scientific research, statistical analysis, data quality, business intelligence and relational databases.

Based in Vienna, Austria.

[Data analytics portfolio](#data-analytics-portfolio) · [Scientific computing](#scientific-computing-and-research-software) · [Additional software](#additional-software-projects)

![Python](https://img.shields.io/badge/Python-4477AA?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4477AA)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4477AA?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-CCBB44?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-CCBB44)
![Power Query](https://img.shields.io/badge/Power%20Query-CCBB44)
![R](https://img.shields.io/badge/R-228833?logo=r&logoColor=white)
![Git](https://img.shields.io/badge/Git-228833?logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-228833?logo=linux&logoColor=white)

## Data analytics portfolio

### 01 — [Microscopy Infrastructure Data Analytics](https://github.com/antoinebaudrimont-beep/microscopy-infrastructure-synthetic)

<p align="center">
  <a href="https://github.com/antoinebaudrimont-beep/microscopy-infrastructure-synthetic/blob/main/docs/results/stage6/comparison/figures/figure7_benchmark_comparison.png">
    <img src="https://raw.githubusercontent.com/antoinebaudrimont-beep/microscopy-infrastructure-synthetic/main/docs/results/stage6/comparison/figures/figure7_benchmark_comparison.png" alt="Five-method metadata extraction benchmark showing joint accuracy, coverage and invalid-input handling" width="660">
  </a>
</p>

A reproducible pipeline for collecting, normalizing and validating heterogeneous equipment inventories using synthetic research facility websites.

- **Coverage versus reliability:** Python with Apple Private Cloud Compute as a fallback covered 57 of 60 valid cases versus 40 with rules alone, but correctly handled only 5 of 10 invalid inputs versus 10 with rules alone. No approach accepted an invalid input.
- Best joint field accuracy of 94.3% across five extraction approaches on the synthetic benchmark.
- 216 unique instruments across 66 HTML pages; 71 automated tests.

**Python · Data Engineering · Web Scraping · Applied AI**

**[Repository](https://github.com/antoinebaudrimont-beep/microscopy-infrastructure-synthetic) · [Analytical results](https://github.com/antoinebaudrimont-beep/microscopy-infrastructure-synthetic/tree/main/docs/results) · [AI benchmark](https://github.com/antoinebaudrimont-beep/microscopy-infrastructure-synthetic/blob/main/docs/stage_6c_review.md)**

### 02 — [Retail Performance and Profitability Analysis](https://github.com/antoinebaudrimont-beep/retail-performance-analysis)

<p align="center">
  <a href="https://github.com/antoinebaudrimont-beep/retail-performance-analysis/blob/main/reports/screenshots/01_Overview.png">
    <img src="https://raw.githubusercontent.com/antoinebaudrimont-beep/retail-performance-analysis/main/reports/screenshots/01_Overview.png" alt="Power BI executive dashboard showing historical financial performance and revenue decomposition" width="660">
  </a>
</p>

An end-to-end business intelligence project investigating revenue contraction, profitability, customer retention and commercial recovery opportunities using synthetic retail data.

- **Key finding:** Revenue fell 33.2% between 2023 and 2025, while gross margin remained near 56%. In 2025, lower average order value accounted for 84% of the revenue decline in the decomposition.
- **Quality assurance:** All eight foundational KPIs were independently recalculated in Power Query and reconciled with DAX results.
- 223,974 sales order lines; five interactive management dashboards, customer segmentation and revenue forecasting.

**Power BI · DAX · Business Intelligence · Management Reporting**

**[Repository](https://github.com/antoinebaudrimont-beep/retail-performance-analysis) · [Management report (PDF)](https://github.com/antoinebaudrimont-beep/retail-performance-analysis/blob/main/reports/Retail_Performance_Report.pdf) · [Dashboard screenshots](https://github.com/antoinebaudrimont-beep/retail-performance-analysis/tree/main/reports/screenshots) · [DAX measures](https://github.com/antoinebaudrimont-beep/retail-performance-analysis/blob/main/docs/DAX_MEASURES.md)**

### 03 — [NYC Taxi Mobility Analytics](https://github.com/antoinebaudrimont-beep/nyc-taxi-sql-analysis)

<p align="center">
  <a href="https://github.com/antoinebaudrimont-beep/nyc-taxi-sql-analysis/blob/main/figures/11a_volume_financial_contribution.png">
    <img src="https://raw.githubusercontent.com/antoinebaudrimont-beep/nyc-taxi-sql-analysis/main/figures/11a_volume_financial_contribution.png" alt="NYC taxi analysis comparing recorded trip volume and financial contribution" width="660">
  </a>
</p>

Large-scale urban mobility analysis investigating temporal, geographical, operational and financial patterns in NYC Yellow Taxi records.

- **Performance and validation:** Optimized four analytical queries on 41.17 million analytical records and verified that all four produced byte-for-byte identical CSV results compared with the original versions. Benchmark timings are workload-specific.
- **Key finding:** Airport-related records represented 10.2% of financially eligible records but 27.4% of net recorded charges.
- Relational star schema, data quality assessment and advanced spatiotemporal SQL analysis.

**PostgreSQL · SQL · Relational Modelling · Query Optimization**

**[Repository](https://github.com/antoinebaudrimont-beep/nyc-taxi-sql-analysis) · [Analytical report (PDF)](https://github.com/antoinebaudrimont-beep/nyc-taxi-sql-analysis/blob/main/docs/NYC_Yellow_Taxi_Mobility_2024.pdf) · [SQL queries](https://github.com/antoinebaudrimont-beep/nyc-taxi-sql-analysis/tree/main/sql) · [Query optimization](https://github.com/antoinebaudrimont-beep/nyc-taxi-sql-analysis/blob/main/docs/query_optimization_final.md)**

## Scientific computing and research software

Computational workflows developed in the context of molecular biology, chromosome biology and quantitative microscopy research.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/antoinebaudrimont-beep/sun1-dapi-overlap-analysis-pipeline">SUN-1 / DAPI overlap analysis</a></h3>
      <p align="center"><a href="https://github.com/antoinebaudrimont-beep/sun1-dapi-overlap-analysis-pipeline"><img src="assets/sun1-dapi.png" alt="SUN-1 and DAPI segmentation and overlap analysis" width="340"></a></p>
      <p>Segments SUN-1 and DAPI images with Cellpose and quantifies DAPI overlap and object morphology.</p>
      <p><strong>Python · Cellpose · Segmentation</strong></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/antoinebaudrimont-beep/sun1_aggregate_tracking_analysis">SUN-1 aggregate tracking</a></h3>
      <p align="center"><a href="https://github.com/antoinebaudrimont-beep/sun1_aggregate_tracking_analysis"><img src="assets/sun1-tracking.png" alt="SUN-1 aggregate trajectories and tracking analysis" width="340"></a></p>
      <p>Measures SUN-1 aggregate trajectories, speed and explored area from time-lapse tracking data.</p>
      <p><strong>R · ImageJ · Tracking</strong></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/antoinebaudrimont-beep/sted_synaptonemal_complex_spacing">STED synaptonemal complex spacing</a></h3>
      <p align="center"><a href="https://github.com/antoinebaudrimont-beep/sted_synaptonemal_complex_spacing"><img src="assets/sted-spacing.png" alt="STED intensity profiles and synaptonemal complex spacing" width="340"></a></p>
      <p>Fits Gaussian peaks to STED intensity profiles to measure synaptonemal complex spacing.</p>
      <p><strong>R · STED · Gaussian fitting</strong></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/antoinebaudrimont-beep/chromosome_mask_colocalization_analysis">3D chromosome colocalization</a></h3>
      <p align="center"><a href="https://github.com/antoinebaudrimont-beep/chromosome_mask_colocalization_analysis"><img src="assets/chromosome-colocalization.png" alt="Three-dimensional chromosome mask colocalization" width="340"></a></p>
      <p>Quantifies pairwise voxel overlap between manually segmented 3D chromosome masks.</p>
      <p><strong>Python · Napari · Colocalization</strong></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/antoinebaudrimont-beep/diakinesis_pipeline">Diakinesis analysis pipeline</a></h3>
      <p>Measures 3D distances from DAPI-body centroids to the nearest LMN-1 border voxels in DeltaVision stacks.</p>
      <p><strong>Python · 3D image analysis</strong></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/antoinebaudrimont-beep/ddk-meiotic-resection-analysis">DDK meiotic resection analysis</a></h3>
      <p>Segments DAPI-stained nuclei and quantifies paired-channel fluorescence intensity for meiotic resection research.</p>
      <p><strong>Python · Cellpose · Microscopy</strong></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/antoinebaudrimont-beep/dv_stack_projection_tools">DeltaVision stack projection tools</a></h3>
      <p>Preprocesses multichannel DeltaVision stacks and exports background-subtracted TIFF maximum-intensity projections.</p>
      <p><strong>Python · Fiji/ImageJ</strong></p>
    </td>
  </tr>
</table>

## Technical toolkit

- **Data analytics and engineering:** Python, SQL, PostgreSQL, pandas, NumPy, data validation, data modelling.
- **Business intelligence:** Power BI, Power Query M, DAX, dimensional modelling, management reporting.
- **Scientific computing:** R, SciPy, Matplotlib, statistical analysis, Jupyter.
- **Quantitative imaging:** Fiji/ImageJ, Napari, Cellpose, 3D image analysis, fluorescence microscopy.
- **Reproducible workflows:** Git, GitHub, Linux, Bash, automated testing and technical documentation.

## Additional software projects

Personal software projects involving AI-assisted development, interface design, testing and cross-platform integration.

- [mpv-radio-tray](https://github.com/antoinebaudrimont-beep/mpv-radio-tray) — Internet radio application for Linux and macOS.
- [walite](https://github.com/antoinebaudrimont-beep/walite) — Lightweight, keyboard-driven, unofficial terminal-based WhatsApp client.

