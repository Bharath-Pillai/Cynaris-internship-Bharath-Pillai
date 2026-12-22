# Cynaris-internship-Bharath-Pillai

# UrbanClap (Urban Company) — Demand Forecasting Pipeline

End-to-end demand forecasting system for a home services marketplace. Ingests 12 months of booking data (`aiml_urbanclap_bookings.csv`), engineers lag and rolling features, trains a PyTorch LSTM model, serves 7-day forecasts per city and service via a Flask API, and automates weekly retraining with basic drift monitoring.

## Project Targets (Acceptance Criteria)

- **Accuracy:** MAPE ≤ 12% on a 4-week hold-out test set
- **API:** Flask endpoint returning 7-day forecasts per city + service
- **Automation:** Working weekly retraining cron job
- **Monitoring:** Simple data/prediction drift alert
- **Documentation:** `README.md`, `ARCHITECTURE.md`, and `DEPLOYMENT.md`

## Week-by-Week Work Plan

### Phase 1 — Foundation & Discovery

- **Week 1:** Environment setup, repo structure, review project brief, and finalize plan.
- **Week 2:** Problem definition & data understanding — explore `aiml_urbanclap_bookings.csv`, check missing values, seasonality, and city/service distributions.
- **Week 3:** Build data ingestion & cleaning pipeline (`src/`), create a simple baseline model for benchmarking.

### Phase 2 — Build & Develop

- **Week 4:** Feature engineering — lag features, rolling averages, calendar/day-of-week, and weather features.
- **Week 5:** Baseline model evaluation & feature refinement.
- **Week 6:** Build and train core PyTorch LSTM model (using 4-week hold-out validation).
- **Week 7:** Hyperparameter tuning and experimentation to reach MAPE ≤ 12%.
- **Week 8:** Finalize model artifacts, evaluation plots, and model saving/loading pipeline.

### Phase 3 — Refine & Deliver

- **Week 9:** Build Flask API to serve 7-day forecasts per city + service, plus automated weekly retraining script/cron and simple drift alert.
- **Week 10:** Integration testing, deployment plan, and complete `ARCHITECTURE.md` & `DEPLOYMENT.md`.
- **Week 11:** Final polish, PR review cleanup, and final presentation.
