# Titanic Survival Prediction

## Overview
Classification project predicting passenger survival on the Titanic using the
classic Kaggle dataset. Two models were trained and compared.

## Data Preprocessing
- Filled missing `Age` values with median
- Extracted passenger titles from `Name` column (Mr, Mrs, Miss, Rare, etc.)
- Encoded categorical features (`Sex`, `Embarked`, `Title`)
- Dropped irrelevant columns (`Cabin`, `Ticket`, `Name`, `PassengerId`)

## Models & Results
| Model | Accuracy |
|-------|----------|
| Random Forest | ~82% |
| XGBoost | ~83% |

XGBoost showed slightly better performance and was used for final submission.

## Key Findings
- Passenger class (Pclass) and Sex were the strongest predictors of survival
- Title extraction from names improved model performance
- Women and children had significantly higher survival rates

## Tech Stack
Python · Pandas · Scikit-learn · XGBoost · Matplotlib · Seaborn

## Files
- `main.ipynb` — full preprocessing, modeling and submission
- `titanic_submission.csv` — Random Forest predictions
- `titanic_submission2.csv` — XGBoost predictions
