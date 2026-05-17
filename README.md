Binary classification ML project to predict whether a Santander 
bank customer will make a transaction.

## Results
| Model | ROC-AUC |
|-------|---------|
| Logistic Regression (Baseline) | 0.8595 |
| LightGBM | 0.8940 |
| XGBoost | 0.8922 |
| **Kaggle Public Score** | **0.8966** |

## Methods
- EDA: Class imbalance, feature distributions, correlation analysis
- Models: Logistic Regression, LightGBM, XGBoost
- Validation: 5-Fold Stratified Cross Validation
- Explainability: SHAP + Permutation Feature Importance

## Tech Stack
Python | LightGBM | XGBoost | SHAP | Scikit-learn | Pandas
