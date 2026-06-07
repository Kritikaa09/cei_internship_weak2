# EV Price Prediction and Production Forecasting

## Project Overview

This project implements an end-to-end Machine Learning pipeline on Electric Vehicle (EV) production and pricing data. The workflow covers data preprocessing, exploratory data analysis (EDA), feature engineering, regression modeling, hyperparameter tuning, feature importance analysis, and time-series forecasting.

## Dataset Features

* Year
* Month
* Region
* Model
* Estimated Deliveries
* Production Units
* Average Price (USD)
* Battery Capacity (kWh)
* Range (km)
* CO2 Saved (tons)
* Source Type
* Charging Stations

## Project Workflow

### Data Preprocessing

* Missing value handling
* Duplicate removal
* Data validation

### Exploratory Data Analysis

* Correlation analysis
* Price distribution analysis
* Region-wise production trends
* Model-wise production comparison

### Feature Engineering

* Production Gap
* Production Efficiency
* Price per kWh
* Date feature creation

### Machine Learning Models

1. Linear Regression
2. Random Forest Regressor
3. XGBoost Regressor

### Model Performance

| Model             | R² Score |
| ----------------- | -------- |
| Linear Regression | 0.9032   |
| Random Forest     | 0.9988   |
| XGBoost           | 0.9986   |

### Best Model

Random Forest Regressor achieved the highest performance with an R² score of approximately 99.88%.

### Time Series Forecasting

Prophet was used to forecast future EV production trends for the next 12 months.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
* Prophet

## Results

The project successfully predicts EV prices and forecasts future production trends while identifying the most influential factors affecting EV pricing.

## Future Improvements

* Deployment using Streamlit
* Real-time data integration
* Advanced ensemble techniques
* Model monitoring dashboard
