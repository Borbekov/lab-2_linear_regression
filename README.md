# Lab 2: Linear Regression

Practical exercises from ISLR (Introduction to Statistical Learning) Chapter 3, implemented in Python using the ISLP library and statsmodels.

## Overview

This lab covers simple and multiple linear regression on real datasets, including model diagnostics, non-linear transformations, and interaction terms.

## Datasets

- **Boston** — median home values in Boston suburbs (506 observations, 13 predictors)
- **Carseats** — child car seat sales across 400 locations
- **Auto** — fuel economy data for 392 vehicles
- **Simulated data** — synthetic datasets for exploring regression concepts

## Topics Covered

**Simple Linear Regression**

- Fitting OLS models with `statsmodels`
- Interpreting coefficients, p-values, R², F-statistic, RSE
- Confidence and prediction intervals
- Residual plots and diagnostic analysis

**Multiple Linear Regression**

- Multiple predictors and model matrices
- Feature selection based on p-values
- VIF and multicollinearity detection
- Qualitative predictors and one-hot encoding

**Model Diagnostics**

- Non-linearity detection via residual plots
- Heteroscedasticity (non-constant variance)
- Outlier detection using studentized residuals
- High leverage points via hat matrix diagonal
- Influential points (Cook's distance)

**Non-linear Transformations**

- Log transformation of response variable
- Polynomial features with `poly()`
- Interaction terms
- Model comparison with `anova_lm`

## Key Results

| Dataset           | Predictors | R²   | Notes                            |
| ----------------- | ---------- | ---- | -------------------------------- |
| Boston (simple)   | lstat      | 0.54 | Non-linear relationship detected |
| Boston (multiple) | all        | 0.74 | indus, age insignificant         |
| Auto              | horsepower | 0.61 | U-shape residuals → poly needed  |
| Carseats          | Price, US  | 0.24 | Urban insignificant              |

## Technologies

- Python 3.12
- statsmodels
- ISLP
- pandas, numpy
- matplotlib
