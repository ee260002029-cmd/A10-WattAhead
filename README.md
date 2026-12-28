# A10-WattAhead ⚡
### Electricity Demand Forecasting Using Machine Learning

## Overview

WattAhead is a machine learning project focused on forecasting electricity demand using historical hourly electricity consumption data.

The project explores patterns in electricity demand and develops a predictive model capable of estimating future electricity loads based on historical observations.

The primary objective is to investigate how machine learning can support electricity demand forecasting and contribute to more informed energy planning.

## Objectives

- Analyse historical hourly electricity demand.
- Identify daily, weekly and seasonal consumption patterns.
- Engineer time-based and lag-based features.
- Develop a machine learning forecasting model.
- Evaluate model performance using Mean Absolute Error (MAE).
- Forecast electricity demand for future time periods.

## Dataset

The project uses two datasets:

- **Training dataset:** Historical observations used to train the forecasting model.
- **Validation dataset:** Subsequent observations used to evaluate the model's predictive performance.

The datasets contain timestamps and corresponding electricity demand measurements in MW.

## Methodology

The project follows these stages:

1. Data loading and preprocessing.
2. Exploratory Data Analysis (EDA).
3. Date and time feature extraction.
4. Lag feature engineering.
5. Baseline model development.
6. Random Forest regression.
7. Model evaluation using MAE.
8. Future electricity demand forecasting.

## Machine Learning Model

The primary model developed in this project is **Random Forest Regression**.
The model uses historical electricity demand and time-based features to learn patterns in electricity consumption.

## Evaluation

Model performance is evaluated using Mean Absolute Error (MAE).
A lower MAE indicates that the predicted electricity demand is closer to the actual observed demand.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- GitHub

## Current Status

The project has completed data exploration, feature engineering, baseline evaluation and Random Forest model development.

Further work includes final model evaluation and future electricity demand forecasting.
