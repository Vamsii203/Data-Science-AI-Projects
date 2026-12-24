# Cell Phone Price Range Prediction

**Type:** Data Science project

Predicts the price range of mobile phones (4 classes) from specifications such as RAM, battery power and screen resolution.

## Dataset

`datasets_11167_15520_train.csv`: 2,000 phones, 21 columns; the target `price_range` has 4 balanced classes (500 phones each).

The data is not included in this repository. To run the notebook, place `datasets_11167_15520_train.csv` next to it.

## What I did

- Explored feature distributions and a correlation heatmap (RAM has the strongest relationship with price range; battery power and screen resolution also matter)
- Split the data into train and test sets
- Trained a Random Forest, then scaled the features and trained a Logistic Regression
- Compared the models using accuracy and a classification report

## Results

| Model / Metric | Result |
|---|---|
| Random Forest | 88.8% accuracy |
| Logistic Regression (with scaling) | 97.5% accuracy (best) |

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## Files

- `Cellphone_price_pred-DS_project.ipynb`: the full notebook, from loading the data to evaluating the models

## How to run

1. Install the libraries from `requirements.txt` in the main folder (`pip install -r ../requirements.txt`).
2. Put the dataset next to the notebook.
3. Open `Cellphone_price_pred-DS_project.ipynb` in Jupyter Notebook and run the cells in order.

## Author

Kama Vamsi | [LinkedIn](https://www.linkedin.com/in/vamsi-kama-aa1694270)
