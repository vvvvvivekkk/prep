# Air Quality Prediction — Temporal Fusion Transformer

**Repo:** [vvvvvivekkk/AirQualityPred](https://github.com/vvvvvivekkk/AirQualityPred) · **Last commit:** Mar 2026 · **Tier:** Good ML system project

## Intro
Forecasts PM2.5 and related pollutants for the next hours, next day and up to 72 hours with a Temporal Fusion Transformer, served by FastAPI with a static dashboard.

## Stack and flow
PyTorch Lightning / PyTorch Forecasting TFT, FastAPI, HTML/CSS/JS. `data/generate_sample_data.py` creates synthetic data with seasonality and correlations → `src/data_preprocessing.py` → `src/train_model.py` (features: PM2.5, PM10, NO2, CO, SO2, temperature, humidity, wind speed) → `src/evaluate_model.py` (RMSE, MAE) → `api/main.py` with lazy model loading: `POST /predict-hour`, `/predict-day`, `/predict-range`, `GET /historical`, `/aqi-categories`.

## Strengths
Uses a modern multi-horizon forecasting model and exposes it as a clean API.

## Limitations
Trained on **synthetic** data and no RMSE/MAE numbers are in the README. Commits 17 `lightning_logs/` runs and `__pycache__`. Swap in real CPCB/OpenAQ data and report metrics against a naive baseline.

## Real brief
"Built a multi-horizon (1–72 h) air-quality forecaster with a Temporal Fusion Transformer and a FastAPI service with hourly, daily and range endpoints."
