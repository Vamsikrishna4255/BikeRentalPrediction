# Bike Rental Demand Prediction

## Project Overview

This project uses machine learning regression techniques to predict daily bike rental demand based on environmental, seasonal and calendar-related conditions.

## Dataset

- Daily dataset: 731 records and 16 columns
- Hourly dataset: 17,379 records and 17 columns
- Target variable: `cnt` (Total daily bike rentals)

## Technologies Used

- Python
- Jupyter Notebook
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Joblib

## Models Implemented

- Linear Regression
- Ridge Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Support Vector Regression
- Gradient Boosting
- XGBoost

## Best Model

Ridge Regression with 17 input features achieved the best cross-validation performance.

| Evaluation Metric | Result |
|---|---:|
| Test R² Score | 0.6825 |
| Test MAE | 783.49 |
| Test RMSE | 1056.27 |
| Test MAPE | 133.93% |
| RMSE Improvement Over Benchmark | 58.75% |

The high MAPE was primarily influenced by exceptionally low-demand observations.

## Key Features

- Exploratory data analysis
- Data leakage prevention
- Feature engineering
- Time-series cross-validation
- Hyperparameter tuning
- Feature importance analysis
- Rental demand prediction system

## Project Files

- `Bike_Rental_Prediction.ipynb`
- `requirements.txt`
- `README.md`

## Installation

```bash
pip install -r requirements.txt
```

## Conclusion

The project demonstrates the application of machine learning in bike rental demand prediction, inventory management and operational planning, while identifying limitations during exceptional demand fluctuations.
