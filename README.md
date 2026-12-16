# Building Energy Consumption Analysis

Help building managers save energy and cut costs by understanding electricity usage patterns, identifying unusual consumption, and predicting future needs.

## What This Project Does

This project analyzes electricity usage across 1,636 buildings (parking, lodging, offices, education, retail, and health facilities) from January 2016 to December 2017. It answers four key questions:

1. **Which buildings use energy in a similar way?** (using K-means clustering)
2. **What affects energy use?** (weather, time, building size, building type)
3. **When is energy use unusual?** (anomaly detection for building managers)
4. **How much energy will a building use in the future?** (Random Forest predictions)

## Who Uses This

- **Building managers:** Get a list of unusual energy use to investigate
- **Energy planners:** See predictions of future consumption
- **Organizations:** Understand building groups and get recommendations

## Project Structure

```
energy_consumption/
├── data/
│   ├── raw/              # Original CSV files (don't modify these)
│   │   ├── metadata.csv           # 1,636 buildings with details
│   │   ├── weather.csv            # 331,166 hourly weather readings
│   │   ├── electricity.csv        # 17,544 hourly readings (original)
│   │   └── electricity_cleaned.csv # Same, with outliers removed
│   └── warehouse/        # DuckDB database (created by notebook)
└── notebooks/
    └── energy_consumption.ipynb  # Main analysis (run this)
```

## Quick Start

1. **Install dependencies:**
   ```bash
   uv sync
   ```

2. **Launch Jupyter Lab:**
   ```bash
   uv run jupyter lab
   ```

3. **Open the notebook:** `notebooks/energy_consumption.ipynb`

4. **Run all cells** to build the data warehouse, cluster buildings, find anomalies, and predict future energy use

## What You'll Need

- Python 3.13+
- The notebook automatically installs: `pandas`, `numpy`, `matplotlib`, `seaborn`, `duckdb`, `scikit-learn`

## Key Concepts

- **Study period:** January 2016 - December 2017
- **Train/test split:** Train on Jan 2016 - June 2017, test on July - Dec 2017
- **Fair comparison:** Energy use is divided by building floor area (sqm)
- **Data warehouse:** Uses DuckDB for fast SQL queries on large datasets
- **No future leakage:** Models only use information available at prediction time

## Analysis Steps (in the notebook)

1. Load raw data into DuckDB warehouse
2. Explore the data (1,636 buildings, hourly readings, weather)
3. Build dimensional data warehouse tables
4. Group similar buildings with K-means clustering
5. Analyze what affects energy use
6. Find unusual energy consumption patterns
7. Predict future energy use with Random Forest
8. Evaluate results and make recommendations


