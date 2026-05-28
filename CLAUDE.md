# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Python data analysis project for UK property market data (2022–2024), sourced from the HM Land Registry Price Paid dataset. The main focus is London — the scripts produce summary statistics, charts, and SARIMA time-series forecasts for London property prices and sales volume.

## Environment Setup

```bash
source activate.sh          # activates .venv/bin/activate
pip install -r requirements.txt
```

`statsmodels` is required by `src/time_series_analysis.py` and `src/statistical_models.py` but is **not listed in requirements.txt**. Install it manually if needed:
```bash
pip install statsmodels
```

## Running the Scripts

All scripts live in `scripts/` and add `../src` to `sys.path` at startup, so they can be run from any directory:

```bash
# Nationwide analysis (prices, property types, charts)
python scripts/run_analysis.py

# London-specific analysis (sales volume seasonality, ACF/PACF)
python scripts/london_analysis.py

# SARIMA parameter analysis (stationarity tests, ACF/PACF plots)
python scripts/sarima_analysis.py

# Fit and compare SARIMA models for London price forecasting
python scripts/fit_sarima_model.py

# Compare 8 SARIMA models (weekly + monthly) for London sales volume
python scripts/sarima_model_comparison.py
```

`run_analysis.py` and `london_analysis.py` accept an optional dataset argument:
```bash
python scripts/run_analysis.py [auto|synthetic|real|sample]
```

There are no automated tests.

## Data Sources and Availability

| File | Size | Git status |
|------|------|------------|
| `data/processed/property_data_synthetic.csv` | 1,000 records | Committed |
| `data/samples/property_data_real_sample.csv` | 5,000 records | Committed |
| `data/processed/property_data_real.csv` | ~820K records | Gitignored |
| `data/raw/pp-{2022,2023,2024}.csv` | HM Land Registry raw | Gitignored |

When real data is absent, `load_data()` (in `data_cleaning.py`) auto-falls back to synthetic. Most analysis scripts call `load_multi_year_data()` directly, which raises `FileNotFoundError` if raw files are missing.

To regenerate processed data from raw files, use `scripts/process_real_data.py`. To regenerate synthetic data, run `src/data_generator.py` directly.

## Architecture

### Data flow

```
data/raw/pp-{year}.csv
    → src/data_cleaning.py::clean_multi_year_data()   # cleans & saves processed CSV
    → data/processed/property_data_real.csv

load_multi_year_data()   # reads raw CSVs directly (used by most analysis scripts)
    → filter_london_properties()   # src/data_filters.py
    → analysis functions / time series preparation
    → visualizations saved to outputs/charts/
```

### Module responsibilities

| Module | Role |
|--------|------|
| `src/data_cleaning.py` | CSV loading with dataset fallback, price cleaning (removes < £30k), `clean_multi_year_data()` |
| `src/data_generator.py` | Generates 1,000-record synthetic dataset |
| `src/data_filters.py` | Canonical `LONDON_POSTCODES` set (20 areas), filter helpers |
| `src/analysis.py` | Nationwide aggregations (affordable/expensive areas, inventory) |
| `src/visualizations.py` | Matplotlib charts saved to `outputs/charts/` |
| `src/time_series_analysis.py` | Time series prep, ADF stationarity tests, ACF/PACF plots, seasonal decomposition |
| `src/statistical_models.py` | SARIMA/ARIMA model fitting, comparison, forecasting |

### Key conventions

**DataFrame columns** (after cleaning):
`Price`, `Date` (datetime), `Postcode`, `Postcode_Area` (derived), `Property_Type`, `New_built_indicator`, `Tenure_Type`, `City`

**Postcode_Area derivation** — used consistently across all modules:
```python
np.where(df['Postcode'].str[1].str.isdigit(),
         df['Postcode'].str[0],      # single-letter prefix (e.g. "E")
         df['Postcode'].str[:2])     # two-letter prefix (e.g. "SW")
```

**Encoded values:**
- `Property_Type`: `D`=Detached, `S`=Semi-detached, `F`=Flat/Apartment, `T`=Terraced, `O`=Other
- `Tenure_Type`: `F`=Freehold, `L`=Leasehold
- `New_built_indicator`: `Y`/`N`

**Matplotlib backend:** All visualization code checks `matplotlib.get_backend() != 'Agg'` before calling `plt.show()` to support headless execution. Charts are always saved to `outputs/charts/` at 300 DPI.

**`load_multi_year_data()` duplication:** This function is copy-pasted into `src/analysis.py`, `src/visualizations.py`, and `src/time_series_analysis.py`. The canonical version in `src/data_cleaning.py` is `clean_multi_year_data()` (which also saves to disk). When modifying the loading logic, update all copies.

### SARIMA analysis workflow

1. `sarima_analysis.py` — loads raw data, prepares weekly London price time series, runs stationarity tests, generates ACF/PACF and decomposition plots
2. `fit_sarima_model.py` — tries 5 SARIMA parameter combinations, selects best by AIC, generates 52-week forecast
3. `sarima_model_comparison.py` — compares 8 models across weekly and monthly frequencies for sales volume
4. `london_analysis.py` — combines sales volume seasonality charts with ACF/PACF analysis

SARIMA defaults: weekly data uses `s=52`, monthly uses `s=12`. Models are selected by lowest AIC.
