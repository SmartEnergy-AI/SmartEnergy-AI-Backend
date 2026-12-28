# SmartEnergy AI – Backend

## Project Overview

SmartEnergy AI is an intelligent household electricity consumption forecasting and energy management system designed to help households predict electricity usage, estimate electricity bills and manage their monthly energy budgets.

The backend uses a Household-Relative CatBoost forecasting model trained using Sri Lankan residential electricity consumption data.

The machine learning model is integrated with a Flask REST API that provides forecasting, electricity bill estimation, budget analysis and prediction reliability information to the React frontend.

## Machine Learning Model

| Parameter | Description |
| --- | --- |
| Final Model | Household-Relative CatBoost |
| Algorithm | CatBoostRegressor |
| Learning Type | Supervised Machine Learning |
| Task | Time Series Regression and Forecasting |
| Input | Previous 7 days of electricity consumption |
| Forecast Periods | 1, 7 and 30 days |
| Forecasting Method | Recursive forecasting |
| Forecast Optimization | Historical average blending |

### Model Hyperparameters

| Hyperparameter | Value |
| --- | --- |
| Depth | 8 |
| Learning Rate | 0.05 |
| Iterations | 375 |

### Independent One-Step Test Performance

| Evaluation Metric | Value |
| --- | --- |
| Mean Absolute Error (MAE) | 1.0096 |
| Root Mean Squared Error (RMSE) | 3.7418 |
| R-squared (R²) | 0.9612 |

These evaluation metrics represent independent one-step test performance and do not guarantee the same accuracy for longer forecasting periods.

## Dataset

The model uses the Sri Lankan Residential Electricity Consumption Dataset provided by LIRNEasia through Kaggle.

The dataset provides historical residential electricity consumption information used for data preparation, feature engineering, model training and evaluation.

## Machine Learning Workflow

```text
Sri Lankan Residential Electricity Dataset
                    |
                    v
          Data Preprocessing
                    |
                    v
          Feature Engineering
                    |
                    v
           CatBoost Training
                    |
                    v
        Model Tuning and Evaluation
                    |
                    v
     Household-Relative Forecasting
                    |
                    v
       Recursive Multi-Day Forecasting
                    |
                    v
        Historical Average Blending
                    |
                    v
           Final Forecast Results
```

## Backend Features

### Electricity Consumption Forecasting

- Household-relative electricity forecasting
- Seven consecutive days of electricity consumption as input
- One-day, seven-day and thirty-day predictions
- Recursive multi-day forecasting
- Historical average blending
- Predicted daily average electricity consumption
- Prediction reliability assessment
- Forecasting limitations and warning messages

### Electricity Bill Estimation

- Sri Lankan domestic electricity tariff calculations
- Configurable electricity tariff
- Energy charge calculation
- Fixed charge calculation
- Estimated monthly electricity bills
- Thirty-day billing period
- Tariff effective date information

### Energy Budget Analysis

- Monthly electricity budget analysis
- Estimated electricity bill comparison
- Recommended monthly consumption targets
- Recommended daily electricity limits
- Required electricity consumption reduction
- Budget utilization analysis
- Budget affordability information

### Frontend Integration

- Flask REST API
- JSON request and response handling
- Cross-Origin Resource Sharing (CORS)
- Backend health monitoring
- Model performance information
- Ngrok tunnel integration

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Backend and machine learning development |
| CatBoost | Electricity consumption forecasting |
| Pandas | Data processing and analysis |
| NumPy | Numerical calculations |
| Scikit-learn | Model evaluation |
| Flask | REST API development |
| Flask-CORS | Cross-origin frontend communication |
| Google Colab | Model development and backend execution |
| Google Drive | Dataset and model artifact storage |
| Ngrok | Public backend connection |

## System Architecture

```text
React Frontend
      |
      v
Ngrok Public URL
      |
      v
Flask REST API
      |
      +-- Household-Relative CatBoost Model
      |
      +-- Electricity Tariff Calculation
      |
      +-- Energy Budget Analysis
      |
      +-- Prediction Reliability Assessment
      |
      v
JSON Response to Frontend
```

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | /api/health | Check backend availability |
| POST | /api/predict | Generate electricity consumption forecasts |
| POST | /api/bill | Calculate estimated electricity bills |
| POST | /api/budget | Analyze monthly electricity budgets |
| GET | /api/tariff | Retrieve electricity tariff information |
| GET | /api/model-performance | Retrieve model evaluation information |

## Repository Structure

```text
SmartEnergy-AI-Backend/
|
|-- SmartEnergy_AI_CatBoost.ipynb
|-- sri_lanka_tariff.json
|-- requirements.txt
|-- .gitignore
|-- README.md
```

## Getting Started

### Prerequisites

- Google account
- Google Colab
- Google Drive
- Access to the electricity consumption dataset
- Ngrok account
- Ngrok authentication token

### Backend Setup

1. Clone or download this repository.

```bash
git clone https://github.com/SmartEnergy-AI/SmartEnergy-AI-Backend.git
```

2. Open `SmartEnergy_AI_CatBoost.ipynb` in Google Colab.

3. Connect Google Drive to the Colab runtime.

4. Create a folder named `SmartEnergy_AI` inside MyDrive.

5. Create a folder named `tariff` inside the SmartEnergy_AI folder.

6. Upload `sri_lanka_tariff.json` to the tariff folder.

```text
MyDrive/
└── SmartEnergy_AI/
    └── tariff/
        └── sri_lanka_tariff.json
```

7. Obtain the electricity consumption dataset and configure its location according to the notebook.

8. Install the required Python libraries using the notebook installation cells or the provided requirements file.

```bash
pip install -r requirements.txt
```

9. Run the dataset preparation, feature engineering and model training cells.

10. Save the trained model and configuration files.

11. Add the following secret to Google Colab Secrets:

```text
NGROK_AUTHTOKEN
```

Use your own ngrok authentication token.

12. Run the Flask backend and ngrok integration cells.

13. Copy the generated public backend URL.

14. Configure the frontend `.env` file:

```env
VITE_API_URL=https://your-ngrok-url.ngrok-free.app
```

15. Start the React frontend.

The Google Colab runtime must remain active while using backend prediction and calculation services.

## Electricity Tariff Configuration

The system uses a configurable Sri Lankan domestic electricity tariff for a thirty-day billing period.

**Configured tariff effective date:** 2026-05-11

The tariff configuration is stored in:

```text
sri_lanka_tariff.json
```

Electricity tariff configurations should be reviewed and updated when official tariff revisions occur.

## Testing and Validation

Backend testing includes:

- Backend health check
- Electricity consumption prediction
- One-day forecasting
- Seven-day forecasting
- Thirty-day forecasting
- Electricity bill calculation
- Energy budget analysis
- Electricity tariff retrieval
- Model performance retrieval
- Prediction reliability assessment
- Frontend and backend integration

All six backend API endpoints returned HTTP 200 in the saved notebook test results.

## Security and Configuration

- Ngrok authentication is configured using Google Colab Secrets.
- Authentication tokens should never be hardcoded into the notebook.
- Environment files and sensitive credentials should not be committed to GitHub.
- Dataset files and generated model artifacts are excluded from the repository.
- The application is designed as an academic prototype rather than a production service.

## Limitations

- Electricity forecasts are estimates and are not guaranteed future values.
- Longer forecasting periods may accumulate prediction errors.
- Unusual household consumption patterns may affect forecasting reliability.
- Independent one-step evaluation metrics do not represent guaranteed multi-day forecasting accuracy.
- Actual electricity bills may differ from estimated bills.
- Electricity tariff configurations may require future updates.
- Backend services require an active Google Colab runtime.
- The current backend is not designed as a production-level authenticated service.

## Future Improvements

- Production cloud deployment
- Secure backend authentication
- Cloud database integration
- Real-time smart meter integration
- Automatic electricity consumption monitoring
- Automatic electricity tariff updates
- Expanded residential electricity datasets
- Continuous model performance monitoring

## Frontend Repository

[SmartEnergy AI Frontend](https://github.com/SmartEnergy-AI/SmartEnergy-AI-Frontend)

## Project Organization

[SmartEnergy AI Organization](https://github.com/SmartEnergy-AI)

## Academic Project

**Module:** Applied Machine Learning

**Degree:** BSc (Hons) Software Engineering

**Year:** 2026

---

**SmartEnergy AI – Predict, Plan and Save Energy.**
