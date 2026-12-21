# SmartEnergy AI – Backend

## Project Overview

SmartEnergy AI is a machine learning-based electricity consumption forecasting and energy management system designed for households.

This repository contains the machine learning model, data preprocessing, model evaluation, electricity tariff calculations and Flask REST API implementation.

## Machine Learning Model

The final system uses a custom Hybrid Forecasting Model that combines:

- 50% Linear Regression
- 50% Average-based Forecasting

The system uses the previous seven days of electricity consumption to generate future predictions.

### Supported Forecasting Periods

- Next 1 day
- Next 7 days
- Next 30 days

## Model Performance

| Forecasting Method | Overall Mean RMSE |
|---|---:|
| Hybrid Forecasting | 5.0299 |
| Linear Regression | 5.1981 |
| Average Forecasting | 5.2417 |
| Seasonal Naive | 6.2700 |

The Hybrid forecasting method achieved the lowest overall mean RMSE in the final evaluation.

## Backend Features

- Data preprocessing and feature engineering
- Machine learning model training
- Time-series cross-validation
- Hybrid electricity consumption forecasting
- Prediction reliability analysis
- Sri Lankan electricity bill calculation
- Energy budget analysis
- REST API integration

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Flask
- Flask-CORS
- Ngrok

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/health | Backend health check |
| POST | /api/predict | Generate consumption forecasts |
| POST | /api/bill | Calculate electricity bills |
| POST | /api/budget | Analyse energy budgets |
| GET | /api/tariff | Retrieve tariff information |
| GET | /api/model-performance | Retrieve model evaluation information |

## Getting Started

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Obtain the required household electricity consumption dataset.
4. Configure the required Google Drive paths.
5. Run the data preparation and model training sections or load the required saved model files.
6. Configure the Ngrok authentication token securely.
7. Run the Flask backend startup cells.
8. Copy the generated Ngrok URL and configure the frontend.

## Frontend Repository

[SmartEnergy AI Frontend](https://github.com/SmartEnergy-AI/SmartEnergy-AI-Frontend)

## Limitations

- Predictions depend on historical electricity consumption data.
- Long-term forecasts may have higher prediction errors.
- Electricity bill estimates depend on the configured tariff.
- The backend requires an active runtime and API connection.

## Future Improvements

- Integration with smart meters
- Training with Sri Lankan household datasets
- Cloud-based backend deployment
- Improved forecasting accuracy
- Secure authentication and database integration

## Academic Project

**Module:** Applied Machine Learning

**Degree:** BSc (Hons) Software Engineering

**Year:** 2026

---

Developed as an academic machine learning project to support household electricity consumption forecasting and energy management.
