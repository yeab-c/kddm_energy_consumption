# Energy Consumption Analysis

A Python project for analyzing energy consumption data across multiple utility types including electricity, gas, water, solar, steam, and other resources.

## Overview

This project provides tools and notebooks to analyze building energy consumption data to discover hidden patterns, investigate relationships between energy usage and other factors, and predict future energy consumption using data mining and machine learning techniques.

## Data Sources

The project includes consumption data for:
- **Electricity** - Building electrical usage
- **Gas** - Natural gas consumption
- **Water** - General water usage
- **Solar** - Solar energy generation
- **Steam** - Steam heating systems
- **Chilled Water** - Cooling systems
- **Hot Water** - Hot water systems
- **Irrigation** - Landscape irrigation water
- **Weather** - Environmental conditions data

## Setup

1. Ensure you have Python 3.13+ installed
2. Install dependencies:
   ```bash
   uv sync
   ```

## Usage

### Running Jupyter Lab

```bash
uv run jupyter lab
```

Then open `notebooks/energy_consumption.ipynb` to begin analysis.

### Running as a Script

```bash
uv run energy-consumption
```

## Requirements

- Python >= 3.13
- JupyterLab >= 4.7.0

