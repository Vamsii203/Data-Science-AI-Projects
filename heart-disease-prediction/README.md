# Heart Disease Risk Prediction

**Type:** Data Science project

Predicts the presence of heart disease from patient health measurements and compares four classification models.

## Dataset

`values.csv` (patient features) and `labels.csv` (heart disease label), merged on `patient_id`: 180 patients.

The data is not included in this repository. To run the notebook, place `values.csv, labels.csv` next to it.

## What I did

- Merged the features and labels, and checked for missing values and duplicates (none found)
- Explored class balance, age and cholesterol against heart disease, with a correlation heatmap
- Removed irrelevant columns and encoded categorical variables
- Trained and compared four classification models, and checked the best one with 5-fold cross-validation

## Results

| Model / Metric | Result |
|---|---|
| Logistic Regression | 83.3% accuracy |
| Decision Tree | 77.8% accuracy |
| Random Forest | 86.1% accuracy (best); 80.6% in 5-fold cross-validation |
| XGBoost | 80.6% accuracy |

> The dataset is small (180 patients), so the results can change with a different split; the cross-validation score gives a more careful estimate.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost

## Files

- `Heart_Disease_Pred-DS_Project.ipynb`: the full notebook, from loading the data to evaluating the models

## How to run

1. Install the libraries from `requirements.txt` in the main folder (`pip install -r ../requirements.txt`).
2. Put the dataset next to the notebook.
3. Open `Heart_Disease_Pred-DS_Project.ipynb` in Jupyter Notebook and run the cells in order.

## Author

Kama Vamsi | [LinkedIn](https://www.linkedin.com/in/vamsi-kama-aa1694270)
