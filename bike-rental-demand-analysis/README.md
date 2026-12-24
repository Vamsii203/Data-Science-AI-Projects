# Bike Rental Demand Analysis and Prediction

**Type:** Data Science project

Analyses two years of daily bike rental data and predicts the total daily rentals (`cnt`) from weather, season and calendar features.

## Dataset

`day.csv`: 731 daily records, 16 columns (season, year, month, holiday, weekday, working day, weather, temperature, humidity, wind speed, casual/registered/total rentals).

The data is not included in this repository. To run the notebook, place `day.csv` next to it.

## What I did

- Loaded and checked the data (731 rows, no missing values)
- Explored rentals by season, weather and temperature, with a correlation heatmap
- Dropped `casual`, `registered`, `dteday` and `instant` from the features, since casual + registered add up to the target
- Split the data into train and test sets and trained three regression models

## Results

| Model / Metric | Result |
|---|---|
| Linear Regression | R² 0.828 |
| Random Forest | R² 0.880 |
| XGBoost | R² 0.897 (best) |

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost

## Files

- `Bike_Rental_Pred-DS_Project.ipynb`: the full notebook, from loading the data to evaluating the models

## How to run

1. Install the libraries from `requirements.txt` in the main folder (`pip install -r ../requirements.txt`).
2. Put the dataset next to the notebook.
3. Open `Bike_Rental_Pred-DS_Project.ipynb` in Jupyter Notebook and run the cells in order.

## Author

Kama Vamsi | [LinkedIn](https://www.linkedin.com/in/vamsi-kama-aa1694270)
