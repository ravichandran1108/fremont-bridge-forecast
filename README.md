# Fremont Bridge Bicycle Counter — EDA & 7-Day Forecast

Exploratory data analysis (1 Jan 2023 – 30 Nov 2026) and 7-day daily `Total` crossings forecast (1–7 Dec 2026) for Seattle's Fremont Bridge counter.

## Dataset

- **Portal page:** https://cos-data.seattle.gov/d/65db-xm6k
- **Direct CSV download:** https://cos-data.seattle.gov/api/views/65db-xm6k/rows.csv?accessType=DOWNLOAD
- Save the downloaded file in the repository root as `Fremont_Bridge_-_Combined_Bicycle_and_Scooter_Counter.csv`.

## Deliverables

- `analysis.ipynb` — End-to-end Jupyter notebook performing data cleaning, missing-value treatment, EDA visualization, rolling 7-day backtests, final 7-day forecasting, and PDF report generation.
- `task1_insights.pdf` — 2-page report covering missing-data methodology and key ridership insights.
- `task2_forecast.pdf` — 2-page technical report covering the Ridge forecasting model, rolling backtest MAE/RMSE comparison against seasonal naive, 1–7 Dec 2026 forecast table, and limitations.
- `forecast.csv` — 7-day daily forecast (`2026-12-01` to `2026-12-07`) with seasonal naive baseline values.
- `requirements.txt` — Python package versions used to run the notebook.

## Steps to Reproduce

1. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Ensure `Fremont_Bridge_-_Combined_Bicycle_and_Scooter_Counter.csv` is in the repository root.
3. Execute `analysis.ipynb` from a clean start:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace analysis.ipynb
   ```
   Running the notebook regenerates all charts under `figures/`, `forecast.csv`, `task1_insights.pdf`, and `task2_forecast.pdf`.
