# Way2Agribusiness — Monthly Price Forecasting (Django, FastAPI & AI-ML)

Time-series forecasting solution for predicting average monthly agricultural commodity prices over a **12-month horizon (`Oct 2025 – Sep 2026`)**, paired with a full production deployment, real-time API integration (Django + FastAPI), frontend consumption (Next.js + React Native), and MLOps monitoring blueprint.

## Repository Contents

- `Way2Agribusiness_Price_Forecasting_Assignment.ipynb` — Complete, executed Jupyter Notebook covering data acquisition, cleaning, model benchmarking, 12-month forecasting, business recommendations, and deployment/monitoring architecture (Questions 1–9).
- `price_data.csv` — Historical monthly average price dataset (`2005-01-01` to `2025-09-01`, 249 observations). *(The notebook also auto-downloads the dataset from the official source link if not found locally.)*

## Dataset & Cleaning Summary

- **Schema:** `date` (`YYYY-MM-DD`, ISO 8601) and `avg_monthly_price`.
- **Integrity Audit:** 249 monthly records with 0 missing values, 0 missing months, 0 duplicate dates, and 0 non-positive prices.
- **Anomaly Handling:**
  - Replaced 1 isolated transient spike (`2006-05-01`: `6,000` → `4,696`, +71.4% MoM and 27.8% above the 7-month centered rolling median).
  - Preserved sustained structural regime shifts (`2013-11`, `2021-06`, `2023-12`) so the model adapts to the current price regime rather than clipping recent highs.
  - Flagged 9 consecutive identical monthly quotes as unchanged/forward-filled observations without artificial distortion.

## Model Benchmark (12-Month Holdout: Oct 2024 – Sep 2025)

| Model | MAE | RMSE | MAPE (%) | sMAPE (%) |
| :--- | ---: | ---: | ---: | ---: |
| **Log-SARIMA(1,1,0)(1,0,0,12) with Drift (Selected)** | **1,135.58** | **1,531.51** | **9.05** | **8.36** |
| Holt-Winters Exponential Smoothing | 1,171.49 | 1,556.63 | 9.21 | 8.60 |
| Gradient Boosting Regressor (Recursive) | 1,293.07 | 1,568.01 | 10.06 | 9.42 |
| Seasonal Naive (Baseline) | 2,296.42 | 2,921.06 | 17.35 | 18.52 |

### Selected Model Highlights

- **In-Sample (Training) Performance:** MAE `387.09`, RMSE `829.89`, MAPE `4.96%`, sMAPE `4.86%`.
- **Residual Diagnostics:** Ljung-Box test at lag 12 yields `p = 0.9952`, confirming no unmodeled autocorrelation.
- **12-Month Forecast (`Oct 2025 – Sep 2026`):** Projects prices moving gradually from **15,896.45** (`Oct 2025`) to **16,769.28** (`Sep 2026`) with calibrated 95% prediction intervals.

## Engineering & Production Architecture Covered

1. **Business Strategy & Impact Measurement (Q4–Q5):** Staged procurement, dynamic pricing, farmer advisory, cold-storage allocation, confidence-interval risk hedging, and regional A/B / Difference-in-Differences (DiD) evaluation.
2. **Django Production Deployment (Q6):** Versioned `joblib` model artifacts, cached singleton service layer, PostgreSQL ORM logging (`PriceHistory`, `ForecastLog`), Celery + Redis async retraining, and Docker + Gunicorn + Nginx serving.
3. **Django + FastAPI Real-Time Integration (Q7):** Hybrid architecture pairing Django (auth, ORM, workflows) with a low-latency FastAPI `/api/v1/forecast` inference microservice using Pydantic validation and Redis caching.
4. **Frontend Integration (Q8):** Type-safe Next.js Server Component / Route Handler integration and React Native Axios client with `expo-secure-store` JWT storage and offline caching.
5. **Production Monitoring & Drift (Q9):** Prometheus + Grafana operational metrics, monthly actual-vs-forecast tracking (MAE/MAPE/95% CI coverage), Page-Hinkley/CUSUM + Evidently AI drift alerts, and Champion–Challenger retraining with rollback.

## Quickstart

```bash
git clone [https://github.com/Shravya016/way2agribusiness-price-forecasting.git](https://github.com/Shravya016/way2agribusiness-price-forecasting.git)
cd way2agribusiness-price-forecasting

python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

pip install numpy pandas matplotlib scikit-learn statsmodels requests jupyter
jupyter notebook Way2Agribusiness_Price_Forecasting_Assignment.ipynb
```

## Author

- **Shravya Pamu**
- **GitHub:** [Shravya016](https://github.com/Shravya016)
- **Email:** pamushravya@gmail.com
