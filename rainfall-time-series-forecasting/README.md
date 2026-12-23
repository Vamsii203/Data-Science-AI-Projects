# Rainfall Time Series Forecasting

**Type:** AI / Time Series project

Forecasts monthly total rainfall and the highest daily rainfall for the next 12 months using Holt-Winters exponential smoothing.

## Dataset

`rainfall-monthly-total.csv` and `rainfall-monthly-highest-daily-total.csv`: 462 monthly records each, from January 1982 to June 2020.

The data is not included in this repository. To run the notebook, place `praicp-1004-rainfallts.zip (monthly rainfall CSV files)` next to it.

## What I did

- Parsed the month column into dates and set a time index; no missing values
- Plotted both series to study the long-term trend and yearly seasonality
- Held out the last 12 months as a test set and trained Holt-Winters models (additive trend and seasonality, 12-month period)
- Retrained on the full history and forecast July 2020 onwards

## Results

| Model / Metric | Result |
|---|---|
| Total rainfall | MAE 82.77, RMSE 95.52 on the 12-month holdout |
| Highest daily rainfall | MAE 21.73, RMSE 25.65 on the 12-month holdout |

## Tools

Python, pandas, NumPy, Matplotlib, statsmodels

## Files

- `PRAICP-1004-RainfallTS-Project.ipynb`: the full notebook, from loading the data to evaluating the models

## How to run

1. Install the libraries from `requirements.txt` in the main folder (`pip install -r ../requirements.txt`).
2. Put the dataset next to the notebook.
3. Open `PRAICP-1004-RainfallTS-Project.ipynb` in Jupyter Notebook and run the cells in order.

## Author

Kama Vamsi | [LinkedIn](https://www.linkedin.com/in/vamsi-kama-aa1694270)
