# SmartEnergy AI – Backend

## Project Overview

SmartEnergy AI is a household electricity consumption
forecasting and energy management system.

The backend uses a household-relative CatBoost model
trained using Sri Lankan residential electricity
consumption data.

## Machine Learning Model

- Algorithm: CatBoostRegressor
- Input: Previous 7 days of electricity consumption
- Forecast periods: 1, 7 and 30 days
- Forecasting: Recursive forecasting
- Optimization: Historical average blending

### Model Hyperparameters

- Depth: 8
- Learning rate: 0.05
- Iterations: 375

### Independent One-Step Test Performance

| Metric | Value |
|---|---:|
| MAE | 1.0096 |
| RMSE | 3.7418 |
| R² | 0.9612 |

## Dataset

Sri Lankan Residential Electricity Consumption Dataset
provided by LIRNEasia through Kaggle.

## Backend Features

- Household electricity consumption forecasting
- Sri Lankan electricity bill estimation
- Monthly energy budget analysis
- Prediction reliability assessment
- Model performance information
- Electricity tariff configuration

## Technologies

- Python
- CatBoost
- Pandas
- NumPy
- Scikit-learn
- Flask
- Flask-CORS
- Google Colab
- Google Drive
- Ngrok

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/health | Backend health check |
| POST | /api/predict | Generate electricity forecasts |
| POST | /api/bill | Calculate electricity bills |
| POST | /api/budget | Analyze electricity budgets |
| GET | /api/tariff | Retrieve tariff information |
| GET | /api/model-performance | Retrieve model metrics |

## Getting Started

1. Open SmartEnergy_AI_CatBoost.ipynb in Google Colab.
2. Connect the Google Drive account.
3. Create the SmartEnergy_AI folder in MyDrive.
4. Create a tariff folder inside SmartEnergy_AI.
5. Upload sri_lanka_tariff.json to the tariff folder.
6. Run the dataset preparation and model training cells.
7. Save the trained model and configuration files.
8. Add NGROK_AUTHTOKEN to Google Colab Secrets.
9. Run the Flask backend and ngrok integration cells.
10. Configure VITE_API_URL in the frontend .env file.

## Electricity Tariff

The system uses a configurable Sri Lankan domestic
electricity tariff with a 30-day billing period.

Configured tariff effective date: 2026-05-11.

## Testing

All six backend API endpoints returned HTTP 200
in the saved notebook test results.

## Limitations

- Predictions are estimates, not guaranteed future values.
- Longer forecasts may accumulate prediction errors.
- Actual electricity bills may differ from estimates.
- Tariff configurations may require future updates.
- The backend requires an active Colab runtime.
- This system is an academic prototype.

## Frontend Repository

https://github.com/SmartEnergy-AI/SmartEnergy-AI-Frontend

## Project Organization

https://github.com/SmartEnergy-AI