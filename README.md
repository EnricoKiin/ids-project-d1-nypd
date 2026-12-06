# NYC Crime Analysis

## Authors

- **Enrico Kiin**
- **Ragnar Reino**
- **Siim Marten Haljasmägi**

## Motivation and Goals

New York City publishes detailed records of every arrest and every reported crime complaint. This project turns those raw records into practical insights for residents and visitors deciding where and when to travel, and for the NYPD planning staffing and resource allocation.

The project pursues two goals:

1. **Geographical and temporal crime analysis** - Map where arrests and reported crimes concentrate across NYC by offense severity, using heatmaps. Examine weekly record counts from 2006 to 2025, geographical changes between 2010 and 2025, and offense-severity breakdowns across boroughs.
2. **Weekly arrest-volume prediction** - Predict the total number of arrests in NYC one week ahead from historical weekly counts. Models predict the ratio of the weekly arrest count to a historical baseline, using lagged volumes, yearly patterns, calendar information and holidays. Six regression models and selected ensembles are compared via time-series cross-validation, then tested chronologically on 156 weeks (2023–2025) using MAE, MAPE and WAPE against a four-week rolling-average baseline.

> **Note:** Goal 3 (offense-category analysis and prediction) was originally planned but not pursued. Effort was redirected to improving Goal 2, which was also revised to predict weekly arrest volumes rather than complaint volumes.

## Data Sources

### Dataset 1 - NYPD Arrests Data (Historic)

Published in 2018 by the NYPD, containing historical arrest records dating back to 2006. Data comes from NYPD administrative records reviewed by the Office of Management Analysis and Planning, updated periodically and extended annually. It represents recorded arrests, not all crimes committed - an arrest does not imply guilt.

<div><iframe title="NYPD Arrests Data (Historic)" width="500" height="425" src="https://data.cityofnewyork.us/w/8h9b-rp9u" frameborder="0" tabindex="0" scrolling="no"></iframe><p><a href="https://tylertech.com" target="_blank">Powered by Tyler Technologies.</a></p></div>

### Dataset 2 - NYPD Complaint Data (Historic)

Published in 2016 by the NYPD, containing historical felony, misdemeanor and violation complaints. Data comes from official complaint records reviewed by the Office of Management Analysis and Planning. It only captures incidents recorded by the NYPD - unreported or unrecorded crimes are not represented.

<div><iframe title="NYPD Complaint Data Historic" width="500" height="425" src="https://data.cityofnewyork.us/w/qgea-i56i" frameborder="0" tabindex="0" scrolling="no"></iframe><p><a href="https://tylertech.com" target="_blank">Powered by Tyler Technologies.</a></p></div>

## Repository Structure

| File | Contents |
|---|---|
| `notebooks/data_cleanup.ipynb` | Data cleaning pipeline for both raw datasets; produces the cleaned parquet files. |
| `data/nypd_arrest_clean.parquet` | Cleaned arrest records. |
| `data/nypd_complaints_clean.parquet` | Cleaned complaint records. |
| `Goal1.ipynb` | Geographical and temporal analysis: NYC heatmaps (2010 vs 2025), borough/offense breakdowns, weekly time series. |
| `Goal2.ipynb` | Weekly arrest-volume forecasting: model comparison, cross-validation, walk-forward evaluation. |
| `Project.ipynb` | Project overview: goals, tasks, decisions, scope changes, and links to the goal notebooks. |
| `notebooks/` | Contains `data_cleanup.ipynb` and all homework notebooks connected with the project. |
| `README.md` | This file. |

> **Note:** `Project.ipynb` is an overview/consolidation notebook. The actual analysis lives in the goal notebooks.

## How to Reproduce the Analysis

### 1. Environment

Requires **Python 3.x** with:
pandas, numpy, matplotlib, seaborn, geopandas, contextily,
plotly, plotnine, scikit-learn, statsmodels, requests

Install:
pip install pandas numpy matplotlib seaborn geopandas contextily plotly plotnine scikit-learn statsmodels requests


> The notebooks were developed in Google Colab and mount Google Drive for file access (`google.colab.drive`). Adjust paths accordingly when running locally, and remove the Colab-specific import if not using Colab.

### 2. Get the raw data

Download the raw NYPD arrest and complaint datasets from NYC Open Data and place them in the project directory.

### 3. Clean the data

Run `notebooks/data_cleanup.ipynb` top to bottom. It loads both raw datasets, applies all cleaning steps, and writes the two cleaned parquet files.

### 4. Run the analysis

Open the goal notebooks and run top to bottom:

- `Goal1.ipynb` - geographical and temporal analysis.
- `Goal2.ipynb` - weekly arrest-volume forecasting.

### 5. Results

- **Goal 1** produces the NYC heatmaps (2010, 2025), geographical change maps, borough/offense breakdowns, and weekly time-series visualizations (2006–2025).
- **Goal 2** produces the weekly arrest-volume forecast, model comparison results, and evaluation metrics (MAE, MAPE, WAPE) relative to the four-week rolling-average baseline.
