# NYC Crime Analysis
**NYC Crime Patterns: Geography, Trends & Forecasting**

## Authors

- **Enrico Kiin**
- **Ragnar Reino**
- **Siim Marten Haljasmägi**

## Motivation & Goal

New York City publishes detailed records of every arrest and every reported crime complaint. This project turns those raw records into practical insights for residents and visitors deciding where and when to travel, and the NYPD planning staffing and resource allocation.

The project pursues three goals:

1. **Geographical crime analysis** - Map where arrests and reported crimes concentrate across NYC, broken down by offense category, using heatmaps to surface high- and low-density areas.
2. **Future crime volume prediction** - Predict the total number of reported crimes in the coming week from historical weekly counts, evaluated on spesific time periods.
3. **Crime category analysis and prediction** - Describe how reported crimes distribute across offense categories and how that changes over time, then forecast weekly counts per major offense category.

## Data Sources

### Dataset 1 — NYPD Arrests Data (Historic)

The dataset was first published in 2018 by the New York City Police Department (NYPD). It contains historical records of arrests made in NYC, dating back to 2006.

The data originates from NYPD administrative records documenting arrests made by police officers. Before publication, the data is reviewed by the NYPD's Office of Management Analysis and Planning. The dataset is updated periodically to reflect corrections and changes to existing records, while additional historical data is released annually.

The dataset was made publicly available to promote transparency and allow researchers, policymakers, and residents to examine arrest patterns across NYC.

Importantly, the dataset represents recorded arrests rather than all crimes committed. An arrest does not necessarily mean that the arrested individual was guilty of the alleged offense.

*Source: Footnote and Data Dictionary of NYPD Arrest Data.*

### Dataset 2 — NYPD Complaint Data (Historic)

The dataset was first published in 2016 by the NYPD. It contains historical records of felony, misdemeanor, and violation complaints reported to the NYPD.

The data originates from official police complaint records and is reviewed by the Office of Management Analysis and Planning before publication. The dataset is periodically updated to incorporate corrections, while new historical records are added annually.

Its purpose is to provide public access to reported crime information, allowing researchers, policymakers, and residents to investigate crime trends, geographical patterns, and changes over time.

However, the dataset only captures incidents recorded by the NYPD. Crimes that are never reported or recorded are not represented.

*Source: Footnote and Data Dictionary of NYPD Complaint Data.*

## Repository Structure

| File | Contents |
|---|---|
| `01_data_preparation.ipynb` | Full data cleaning pipeline for both raw datasets. Produces the cleaned parquet files below. |
| `nypd_arrest_clean.parquet` | Cleaned arrest records (selected columns only, categories normalized). |
| `nypd_complaints_clean.parquet` | Cleaned complaint records (selected columns only, categories normalized). |
| `Goal1.ipynb` | Geographical analysis: NYC heatmaps (2010 vs 2020), borough/offense breakdowns. (Development notebook) |
| `Goal2.ipynb` | Weekly crime-volume forecasting model + evaluation. (Development notebook) |
| `Goal3.ipynb` | Offense-category distribution analysis + per-category forecasting. (Development notebook) |
| `Project.ipynb` | Final notebook |
| `README.md` | This file |

> **Note:** `Goal1/2/3.ipynb` are working development notebooks. The final deliverable consolidates all three goals into `Project.ipynb`.

## How to Reproduce the Analysis

### 1. Environment

Requires **Python 3.x** with:

```
pandas, numpy, matplotlib, seaborn, geopandas, contextily,
plotly, pyarrow, scikit-learn, statsmodels
```

Install:

```
pip install pandas numpy matplotlib seaborn geopandas contextily plotly pyarrow scikit-learn statsmodels
```

### 2. Get the raw data

Download the raw NYPD arrest and complaint datasets from NYC Open Data and place them in the project directory.

### 3. Clean the data

Run `01_data_preparation.ipynb` top to bottom. It loads the two raw datasets, applies all cleaning steps, and writes `nypd_arrest_clean.parquet` and `nypd_complaints_clean.parquet`. The notebook is self-contained, everything needed to reproduce the cleaned files is in it.

### 4. Run the analysis

Open the goal notebooks (or the final `Project.ipynb`) and run top to bottom. Each notebook loads the cleaned parquet files.

### 5. Results

- **Goal 1** produces the NYC heatmaps (2010, 2020) and borough/offense breakdowns.
- **Goal 2** produces the weekly-volume forecast and evaluation metrics.
- **Goal 3** produces category distributions and per-category forecasts.
