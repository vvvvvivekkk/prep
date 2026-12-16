# Crime Rate Prediction System — India

**Repo:** [vvvvvivekkk/CrimeRatePrediction](https://github.com/vvvvvivekkk/CrimeRatePrediction) · **Last commit:** Mar 2026 · **Tier:** Full-stack ML demo

## Intro
A FastAPI + SQLite web app that forecasts crime rates for 29 Indian states, with a Leaflet choropleth map, Chart.js dashboards, PDF reports and CSV exports.

## Stack and flow
FastAPI, SQLite, scikit-learn, XGBoost, Leaflet, Chart.js. `dataset_generator.py` creates 29 states × 15 years of synthetic data (an optional `real_dataset_loader.py` exists) → `preprocessing.py` → `ml_model.py` trains Linear Regression, Random Forest and XGBoost, keeps the best by R² (`model_metrics.json`) → `forecasting.py` predicts 5 or 10 years → dashboard, `report_generator.py` PDFs.

## Strengths
Complete product shell (map, charts, reports, exports) and model selection by metric.

## Limitations
Trained on **synthetic** data, so forecasts mean nothing in the real world; say this up front. Year-wise forecasting with tabular regressors ignores time-series structure.

## Real brief
"Built a FastAPI dashboard that trains and compares regression models (LR, RF, XGBoost) and visualises 5–10-year state-level forecasts on a Leaflet choropleth with PDF/CSV export (synthetic data)."
