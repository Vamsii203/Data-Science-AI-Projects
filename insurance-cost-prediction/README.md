# Insurance Cost Analysis and Prediction

**Type:** Data Science project

Explores what drives individual medical insurance charges and predicts `charges` with regression models.

## Dataset

Medical insurance data: 1,338 records, 7 columns (age, sex, BMI, children, smoker, region, charges).

The data file is not included in this repository.

## Key findings

- Smokers have much higher charges than non-smokers
- Higher BMI is associated with higher charges

## What I did

- Checked the data: no missing values or duplicates
- Explored the charges distribution (right-skewed) and how smoker status, BMI and number of children relate to charges
- One-hot encoded the categorical columns (sex, smoker, region)
- Trained and compared four regression models on a train/test split

## Results

| Model / Metric | Result |
|---|---|
| Linear Regression | R² 0.87 |
| Decision Tree (max depth 5) | R² 0.85 |
| Random Forest | R² 0.88 |
| XGBoost | R² 0.88 |

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost

## Files

- `Insurance_Cost_Pred-DS_Project.ipynb`: the full notebook, from loading the data to evaluating the models

## How to run

1. Install the libraries from `requirements.txt` in the main folder (`pip install -r ../requirements.txt`).
2. Put the dataset next to the notebook.
3. Open `Insurance_Cost_Pred-DS_Project.ipynb` in Jupyter Notebook and run the cells in order.

## Author

Kama Vamsi | [LinkedIn](https://www.linkedin.com/in/vamsi-kama-aa1694270)
