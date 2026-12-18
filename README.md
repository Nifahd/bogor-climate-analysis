# Bogor (Citeko Station) Monthly Climate Analysis: Dec 2024 – Nov 2026

![Python](https://img.shields.io/badge/Python-3.13+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-3.1+-150458.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualizations-11557c.svg)

## Overview
An exploratory and diagnostic climate analysis of monthly meteorological observations from **Stasiun Meteorologi Citeko** (WMO ID `96751`, elevation `920 m`) in Bogor Regency, West Java, covering **24 consecutive months (December 2024 – November 2026)**.

This project combines a reproducible Python data-cleaning pipeline with statistical analysis and focused two-variable visualizations to examine seasonal rainfall contrasts, temperature behavior, and linear relationships across key micro-climate variables.

## Problem Statement
High-elevation areas in Bogor such as Citeko sit near upstream watersheds and agricultural zones where shifting seasonal patterns directly affect local water management and farming schedules. Calendar-based seasonal assumptions have become increasingly unreliable—as seen in the sharp shift from a wet dry-season in mid-2025 to severe rainfall deficits in mid-2026.

At the same time, official public meteorological records from BMKG are distributed in semi-structured Excel files containing multi-row station headers, trailing legend notes, and non-standard missing-value codes (`8888`/`9999`), making manual spreadsheet processing slow and error-prone.

This project addresses both challenges by:
1. Automating ingestion and cleaning of raw BMKG monthly Excel files into an analysis-ready CSV dataset.
2. Quantifying seasonal contrasts, extreme rainfall thresholds, and empirical correlations among climate variables.

## Data Source & Scope

| Attribute | Detail |
|---|---|
| **Source** | [BMKG Data Online](https://dataonline.bmkg.go.id/) (Monthly Climate Observations) |
| **Station Name** | Stasiun Meteorologi Citeko (WMO ID `96751`) |
| **Location** | Latitude `-6.70000`, Longitude `106.85000`, Elevation `920 m` |
| **Time Coverage** | December 2024 – November 2026 (`24` monthly records) |
| **Variables** | `rainfall` (mm), `wind_speed` (m/s), `wind_avg` (m/s), `hum_avg` (%), `sunshine` (hours), `temp_max` (°C), `temp_min` (°C), `temp_avg` (°C), `wind_dir`, `wind_dir_car` |

## Methodology

1. **Data Ingestion & Cleaning (`src/clean_data.py`):**
   * Loads all `.xlsx` files from `data/raw/` using `skiprows=6` to bypass the station metadata header block.
   * Parses `Periode` strictly with `%Y-%m` (`errors="coerce"`) and drops invalid rows, automatically removing blank separators and trailing `KETERANGAN:` footer notes.
   * Enforces numeric types across all 8 quantitative variables and defensively converts BMKG special missing codes (`8888` = unmeasured, `9999` = no observation) into `NaN`.
   * Sorts records chronologically, removes duplicate periods, and exports the clean dataset to `data/processed/cleaned_citeko_monthly.csv`.
2. **Feature Engineering:**
   * Extracts `year` and `month` from `Periode`.
   * Classifies each month into Indonesia's standard seasonal windows: **Wet Season** (October–March) and **Dry Season** (April–September).
3. **Statistical Analysis (`notebooks/01_exploratory_analysis.ipynb`):**
   * Computes descriptive statistics (mean, median, standard deviation, quartiles) for all numerical climate variables.
   * Evaluates extreme monthly rainfall using the Interquartile Range (**IQR**) upper fence ($\text{Q3} + 1.5 \times \text{IQR}$).
   * Compares Wet Season vs. Dry Season averages across rainfall, humidity, sunshine duration, and mean temperature.
   * Measures linear and monotonic relationships between variable pairs using **Pearson (*r*)** and **Spearman (*ρ*)** correlation coefficients with *p*-value significance tests.
4. **Visualization Design:**
   * Every figure is intentionally restricted to **two variables** (single line, single bar series, or point-only scatter plot) with concise titles to keep patterns clear and free from visual clutter.

## Key Findings

* **Temperature Stability:** Monthly mean temperature (`temp_avg`) averaged **21.69 °C** (SD `0.57 °C`), fluctuating within a narrow highland band between **20.3 °C** (January 2026) and **22.7 °C** (November 2026).
* **Sharp Inter-Annual Dry-Season Contrast:** Monthly rainfall averaged **255.04 mm** (median **262.55 mm**, SD `150.27 mm`). While **March 2025** peaked at **542.4 mm**—just below the IQR outlier threshold of **545.71 mm**—the June–August dry season shifted dramatically from **167.3–308.2 mm** in 2025 down to **9.0–17.3 mm** in 2026 (lowest in **August 2026** at **9.0 mm**).
* **Seasonal Split:** Average Wet Season rainfall (**340.80 mm/month**) was more than double the Dry Season average (**169.28 mm/month**), accompanied by higher humidity (**87.62%** vs. **82.99%**) and shorter sunshine duration (**2.43 hours** vs. **4.54 hours**).
* **Empirical Variable Relationships (Pearson):**
  * **Positive Correlation — Rainfall vs. Humidity:** *r* = +0.77 (*p* < 0.001).
  * **Negative Correlation — Sunshine Duration vs. Humidity:** *r* = -0.89 (*p* < 0.001); Rainfall vs. Sunshine also showed a strong inverse link (*r* = -0.81, *p* < 0.001).
  * **No Linear Correlation — Max vs. Min Temperature:** *r* = +0.03 (*p* = 0.89).

### Visualizations

![Monthly Mean Temperature](outputs/figures/temperature_trend.png)

![Monthly Total Rainfall](outputs/figures/monthly_rainfall.png)

| Positive Correlation | Negative Correlation | No Correlation |
|---|---|---|
| ![Positive Correlation: Rainfall vs Humidity](outputs/figures/corr_positive_rainfall_humidity.png) | ![Negative Correlation: Sunshine vs Humidity](outputs/figures/corr_negative_sunshine_humidity.png) | ![No Correlation: Max vs Min Temperature](outputs/figures/corr_none_tmax_tmin.png) |

### Data Quality Notes
* **Completeness:** Zero missing values (`0 NaN`) and zero `8888`/`9999` codes were present across the 24-month sample.
* **Zero-Variance Column:** `wind_dir_car` recorded `'C'` (*Calm*) in all 24 months and was therefore excluded from correlation analysis.

## Project Structure

```text
bogor-climate-analysis/
├── data/
│   ├── raw/
│   │   └── DataIklimBulanan_2024-12_2026-11.xlsx   # Immutable raw BMKG export
│   └── processed/
│       └── cleaned_citeko_monthly.csv              # Cleaned output from src/clean_data.py
├── notebooks/
│   └── 01_exploratory_analysis.ipynb               # EDA, statistical tests, and figure generation
├── outputs/
│   └── figures/
│       ├── temperature_trend.png
│       ├── monthly_rainfall.png
│       ├── corr_positive_rainfall_humidity.png
│       ├── corr_negative_sunshine_humidity.png
│       └── corr_none_tmax_tmin.png
├── src/
│   ├── __init__.py
│   └── clean_data.py                               # Automated BMKG Excel cleaning pipeline
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup & Reproducibility

### Prerequisites
* Python 3.13+ (with `pip` and `venv`)
* Git
* Jupyter or VS Code (optional, to run the notebook)

### Step-by-Step Execution
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Nifahd/bogor-climate-analysis.git](https://github.com/Nifahd/bogor-climate-analysis.git)
   cd bogor-climate-analysis
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   ```
   * **Linux / WSL / macOS:**
     ```bash
     source .venv/bin/activate
     ```
   * **Windows (PowerShell / CMD):**
     ```bash
     .venv\Scripts\activate
     ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the data-cleaning pipeline:**
   ```bash
   python src/clean_data.py
   ```
   This reads all `.xlsx` files in `data/raw/` and generates `data/processed/cleaned_citeko_monthly.csv`.

5. **Reproduce statistical analysis and figures:**
   Open `notebooks/01_exploratory_analysis.ipynb` in VS Code or Jupyter (using the `.venv` kernel) and run all cells to verify all statistical tests and regenerate the 5 charts in `outputs/figures/`.

## Limitations & Future Improvements
* **Sample Window:** A 24-month record captures short-term seasonal contrasts and inter-annual anomalies, but cannot support long-term climate change claims (which typically require 10–30 years of records).
* **Multi-Year Expansion:** `src/clean_data.py` already supports batch ingestion via `*.xlsx`; adding historical BMKG exports (e.g., 2016–2024) into `data/raw/` will automatically scale the dataset to a 10-year series.
* **Scripted Visualization & Forecasting:** Next iterations will extract chart generation into a standalone `src/visualize.py` CLI script and explore baseline time-series forecasting (SARIMA/Prophet) once multi-year records are integrated.