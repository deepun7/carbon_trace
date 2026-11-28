# Automated Organizational Carbon Footprint & OWID Benchmark Report — Apex Manufacturing Pvt Ltd

> **Data Provenance & Boundary Notice:** Organization activity records in this prototype report are **SYNTHETIC_DEMO** data (`SQLITE_DEMO_DB (enterprise_telemetry.db)`), aggregated across **2 facilities** for **Apex Manufacturing Pvt Ltd**. Estimates reflect **included activity categories only** (stationary diesel/natural gas, diesel fleet, purchased grid electricity, business flights, and HGV road freight), not a complete corporate inventory. National macro benchmark data is sourced from the **Our World in Data (OWID) CO2 Dataset** for **India**.

## 1. Executive Summary & Corporate Carbon Trajectory
Between **2000** and **2023**, **Apex Manufacturing Pvt Ltd** recorded a starting organizational footprint (across included categories) of **2322.11 tCO2e** and a latest annual footprint of **4212.46 tCO2e**, representing a net change of **81.41%** and a compound annual growth rate (CAGR) of **2.62%**. Cumulative emissions across the period totaled **77024.13 tCO2e**.

| Metric Category | Organizational Value (Apex Manufacturing Pvt Ltd) | National OWID Benchmark (India) |
| :--- | :--- | :--- |
| **Data Provenance & Boundary** | **SYNTHETIC_DEMO (2 Facilities, Included Categories)** | **OWID National Macro Dataset** |
| **Latest Annual Emissions (2023)** | **4212.46 tCO2e** | **3049.351 Mt CO2** |
| **Net Trajectory Change (2000–2023)** | **81.41%** | **217.7%** |
| **Compound Annual Growth Rate (CAGR)** | **2.62%** | **5.15%** |
| **CAGR Decoupling Alpha** | **-2.53%** | Baseline Reference |

## 2. Included GHG Scope 1, 2 & 3 Activity Categories & Factor Citations
Facility-level operational inputs were aggregated by `(org_id, year)` and converted into **tCO2e** using documented conversion factors (Registry `2024.3`).
> **Static Reference Factor Limitation:** Static 2024 reference emission factors are applied across all historical years in this prototype for consistent trend comparison; formal historical regulatory accounting requires year-specific annual grid and fuel factors.
- **Scope 1 (Included Stationary & Fleet Combustion):** **897.84 tCO2e**
  - *Stationary Diesel:* `2.68787 kg CO2e/L` — UK DESNZ / DEFRA Greenhouse Gas Conversion Factors 2024 (https://www.gov.uk/government/collections/government-conversion-factors-for-company-reporting)
  - *Natural Gas:* `2.02135 kg CO2e/m3` — US EPA GHG Emission Factors Hub (2024) (https://www.epa.gov/climateleadership/ghg-emission-factors-hub)
  - *Fleet Transport (Assumed Diesel LCV Average):* `0.17048 kg CO2e/km` — UK DESNZ 2024 Conversion Factors (Average Diesel Van / LCV)
- **Scope 2 (Purchased Electricity — Location-Based):** **2803.14 tCO2e**
  - *Grid Emission Factor (India):* `0.716 kg CO2e/kWh` — Central Electricity Authority (CEA) India CO2 Baseline Database v19.0 (2023-24) (https://cea.nic.in/cdm-co2-baseline-database/)
- **Scope 3 (Included Business Air Travel & HGV Road Freight Only):** **511.48 tCO2e**
  - *Business Air Travel:* `0.15102 kg CO2e/pkm` — UK DESNZ 2024 Business Travel - Air (without radiative forcing)
  - *HGV Road Freight:* `0.10455 kg CO2e/ton-km` — UK DESNZ 2024 Freighting Goods - All HGV Average

## 3. MCA CIN Registry & BRSR Principle 6 Provenance
- **Company:** Apex Manufacturing Pvt Ltd
- **MCA CIN:** Not available
- **BSE Code:** Not available
- **NSE Symbol:** Not available
- **Filing section:** Not available
- **BRSR metadata provenance:** Not available
- **BRSR source:** Not available
- **Operational activity provenance:** SYNTHETIC_DEMO (generated demo activity is not a reported BRSR value)
- **Document format & extraction engine:** NATIVE_DIGITAL_TEXT (1 pages, pdfplumber+pypdf)
- **Reported energy consumption:** Not present in the registry or uploaded filing
- **Reported Scope 1 (BRSR):** Not reported; reconciliation unavailable
- **Reported Scope 2 (BRSR):** Not reported; reconciliation unavailable
- **Reported Scope 3 (BRSR):** Not reported / optional
- **Total Extracted Footprint:** None tCO2e

## 4. National Benchmarking Against OWID Macro Telemetry
National territorial emissions for **India** from the Our World in Data (OWID) dataset reached **3049.351 Mt CO2** with a national CAGR of **5.15%**. Organizational estimates (`tCO2e`) are maintained strictly separate from national macro totals (`Mt CO2`).

## 5. Walk-Forward Forecast (2024–2030) vs Baseline & Anomaly Method Agreement

> ✔️ **Baseline Comparison Note:** Ridge Walk-Forward RMSE (297.38 tCO2e) outperformed Naive Persistence Baseline RMSE (356.36 tCO2e) by 16.55%.

- **Walk-Forward Evaluation Window:** **2014–2023** (**10** expanding one-step-ahead test folds).
- **Primary Model (Autoregressive Ridge (Walk-Forward CV)):** **RMSE = 297.38 tCO2e**, **MAE = 193.41 tCO2e**, **MAPE = 5.49%**, **Out-of-Sample R² (Variance Explained vs Mean Baseline, NOT Accuracy) = -0.032**.
- **Baseline Comparison (Naive Persistence Baseline (y_t = y_{t-1})):** **Naive RMSE = 356.36 tCO2e**, **Naive MAE = 253.06 tCO2e**, **Naive MAPE = 7.01%** (RMSE Skill vs Baseline: **16.55%**).
- **Anomaly Method Agreement (Isolation Forest vs Parametric Z-Score (Inter-Method Agreement)):** **Agreement F1 = 1.0** (Precision: `1.0`, Recall: `1.0`). *Note: This measures agreement between two unsupervised methods (Isolation Forest vs Z-Score), not ground-truth accuracy.*
- **Optional Exploratory Scope Pattern Grouping:** Exploratory K-Means Scope Pattern Grouping (k=3) Silhouette Score = **0.5492**.

### Detected Statistical Volatility Outliers (`|Z| >= 1.65`)
| Year | Organizational Emissions | YoY Change | Z-Score | Classification |
| :--- | :--- | :--- | :--- | :--- |
| 2008 | 2585.43 tCO2e | -12.47% | -2.09 | CONTRACTION_OUTLIER |
| 2020 | 3193.95 tCO2e | -20.79% | -3.22 | CONTRACTION_OUTLIER |
| 2021 | 3831.05 tCO2e | 19.95% | 2.32 | SURGE_OUTLIER |

### 2024–2030 Illustrative Walk-Forward Projection
*Note: Projections from limited annual observations are illustrative trend extrapolations. The error band (`±1.96 × Walk-Forward RMSE × √step`) is an approximate heuristic error band, not a formally calibrated 95% prediction interval.*
| Year | Projected Footprint | Approximate Error Band (±1.96 × RMSE × √step) |
| :--- | :--- | :--- |
| 2024 | 4194.83 tCO2e | 3611.98 – 4777.69 tCO2e |
| 2025 | 4247.01 tCO2e | 3422.73 – 5071.3 tCO2e |
| 2026 | 4316.99 tCO2e | 3307.46 – 5326.53 tCO2e |
| 2027 | 4391.5 tCO2e | 3225.79 – 5557.22 tCO2e |
| 2028 | 4467.17 tCO2e | 3163.87 – 5770.48 tCO2e |
| 2029 | 4543.14 tCO2e | 3115.44 – 5970.84 tCO2e |
| 2030 | 4619.18 tCO2e | 3077.08 – 6161.27 tCO2e |

## 6. Automated Decarbonization Roadmap & Scope Abatement Actions
1. **Scope 2 Renewable Electricity Procurement:** Transitioning purchased facility electricity (`2803.14 tCO2e`) to renewable PPAs reduces location-based grid exposure (`0.716 kg CO2e/kWh`).
2. **Scope 1 Thermal & Fleet Decarbonization:** Electrifying diesel commercial fleets and upgrading stationary combustion units across all **2 facilities**.
3. **Scope 3 Freight & Aviation Optimization:** Shifting HGV road freight (`0.10455 kg CO2e/ton-km`) to rail corridors and prioritizing virtual collaboration.
