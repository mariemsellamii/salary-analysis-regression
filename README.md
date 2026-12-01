# Salary Analysis: Regression Diagnostics and Inference vs Prediction

Two notebooks on salary data, comparing interpretable models with
high-accuracy predictive models.

## Notebooks
**01_regression_diagnostics.ipynb**
Multiple linear regression on the Data Science Salaries 2023 dataset (Kaggle).
- OLS model and summary
- Residual analysis: residuals vs fitted, Q-Q plot, scale-location
- Tests: Jarque-Bera (normality), Breusch-Pagan (heteroscedasticity)
- Multicollinearity with VIF
- Influential points with Cook's distance and leverage
- Fixes: robust standard errors (HC3), weighted least squares, Ridge and Lasso

**02_inference_vs_prediction.ipynb**
Software Professional Salaries dataset (Kaggle).
- Data cleaning, log-transformed salary, feature engineering
- Inference: OLS, Ridge, Lasso, ElasticNet (coefficients and p-values)
- Prediction: Random Forest, XGBoost, LightGBM, HistGradientBoosting
  with randomized hyperparameter search and cross-validation
- Comparison of models by R², RMSE and MAE



## Technologies
Python, pandas, NumPy, statsmodels, scikit-learn, XGBoost, LightGBM,
matplotlib, seaborn

## Data
Datasets are from Kaggle: [add the two links here]

## How to run
Open each notebook in Google Colab, upload the dataset when asked,
and run all cells.
