# Sales Forecasting & Optimization System

Graduation project for the **IBM AI & Data Science (DEPI)** track.

An end-to-end machine learning project that predicts retail `Sales` values from order data (Superstore-style dataset), compares several regression models, and serves the best one through a Flask API, a Streamlit app, and an interactive Dash dashboard.

## Live Demos

- **Streamlit app:** https://depi-sales-prediction-app.streamlit.app/
- **Flask app:** https://confident-goldy-vmrmuhvmedd-ff7926b4.koyeb.app/

> Free hosting tiers may sleep when idle. The first load can take a few seconds.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Dataset](#dataset)
3. [Methodology](#methodology)
4. [Results](#results)
5. [Project Structure](#project-structure)
6. [Installation](#installation)
7. [Usage](#usage)
8. [Known Limitations](#known-limitations)
9. [Future Work](#future-work)
10. [Authors](#authors)

## Project Overview

The goal is to predict the `Sales` value of an order from its attributes (product category, region, segment, quantity, discount, shipping details, and date-based features). The project covers the full workflow:

- Data cleaning and feature engineering
- Exploratory data analysis (EDA) and statistical tests
- Training and tuning multiple regression models
- Model comparison and feature importance
- Deployment as a web API and web apps
- An interactive dashboard for business exploration

**Problem type:** supervised regression at the order level (not a time-series forecast of aggregated sales).

## Dataset

File: `data/stores_sales_forecasting.csv`

| Column group | Examples |
| --- | --- |
| Order info | Order ID, Order Date, Ship Date, Ship Mode |
| Customer | Customer ID, Customer Name, Segment |
| Location | Country, City, State, Postal Code, Region |
| Product | Product ID, Category, Sub-Category, Product Name |
| Numeric | Sales (target), Quantity, Discount, Profit |

## Methodology

1. **Cleaning:** drop duplicates, parse dates, sort by order date (2,121 orders, Jan 2014 - Dec 2017, no missing values).
2. **Leakage-free features:** only information known at order time (sub-category, ship mode, segment, region, quantity, discount, effective quantity = quantity x (1 - discount), month, quarter, day of week). `Profit` and any aggregate built from `Sales` are excluded.
3. **EDA & statistical tests:** distributions, correlations, category analysis, ANOVA, Pearson.
4. **Time-based split:** train on 2014-2016 (1,435 orders), test on 2017 (686 orders).
5. **Models:** Ridge, Random Forest, Gradient Boosting inside one scikit-learn `Pipeline` (OneHotEncoder + scaler, log-target), tuned with `GridSearchCV` + `TimeSeriesSplit`.
6. **Baselines:** global mean, mean per sub-category, and a pricing rule (sub-category unit price x quantity x (1 - discount)).
7. **Monthly forecast:** trend + month-seasonality model compared with a seasonal-naive baseline (train 2014-2016, test 2017).

## Results

All numbers are on the 2017 hold-out set (never seen in training or tuning).

### A) Order-level sales estimate (686 test orders)

| Model | R2 | MAE | RMSE | WAPE |
| --- | --- | --- | --- | --- |
| Baseline: global mean | -0.01 | 312.85 | 454.45 | 99.6% |
| Baseline: mean per sub-category | 0.20 | 253.59 | 404.88 | 80.8% |
| Baseline: unit price x qty x (1 - discount) | 0.48 | 162.94 | 324.05 | 51.9% |
| Ridge | 0.39 | 172.54 | 352.88 | 55.0% |
| Random Forest | 0.45 | 169.68 | 335.85 | 54.0% |
| **Gradient Boosting** | **0.46** | 167.62 | 331.03 | 53.4% |

The machine-learning models clearly beat naive averages, but they only match the simple pricing-rule baseline.

### Key finding: Sales is almost a formula

In this dataset, `Sales = product unit price x Quantity x (1 - Discount)` holds for almost every product (367 of 375 have a constant unit price; 8 vary). When the product's catalog price is known (98.8% of 2017 products appeared in the training period), the formula reaches **R2 = 0.97, WAPE = 2.1%**. This is deterministic arithmetic, not machine learning, so the useful business insight is price lookup rather than prediction.

### B) Monthly sales forecast (12 test months, 2017)

| Method | R2 | MAE | WAPE |
| --- | --- | --- | --- |
| Seasonal naive (same month last year) | 0.79 | 3,747 | 20.9% |
| Seasonal naive x last YoY growth | 0.73 | 3,879 | 21.6% |
| Trend + month seasonality (Ridge) | 0.77 | 3,957 | 22.1% |

With only 36 training months, the model does not beat the seasonal-naive baseline. Strong seasonality (peaks in September, November, and December) explains most of the signal.

## Project Structure

```
Sales-Forecasting-Optimization/
├── data/
│   ├── stores_sales_forecasting.csv
│   └── output.csv
├── notebooks/
│   └── forecasting_model.ipynb      # cleaning, EDA, modeling, tuning
├── train_model.py                   # leakage-free training pipeline
├── models/
│   ├── sales_pipeline.joblib
│   ├── monthly_forecaster.joblib
│   ├── metrics.json
│   └── feature_importance.csv
├── flask_app/                       # REST API + web page
│   ├── app.py
│   ├── best_model.pkl
│   ├── features_columns.pkl
│   ├── static/
│   └── templates/
├── streamlit_app/                   # interactive prediction app
│   ├── app.py
│   ├── best_model.pkl
│   └── features_columns.pkl
├── dashboard/                       # Dash/Plotly dashboard
│   ├── dashboard_app.ipynb
│   └── cleaned_data.csv
├── requirements.txt
└── README.md
```

## Installation

```bash
git clone https://github.com/mostafa-osama03/Sales-Forecasting-Optimization.git
cd Sales-Forecasting-Optimization

python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows

pip install -r requirements.txt
```

## Usage

**Explore the notebook**

```bash
jupyter lab
# open notebooks/forecasting_model.ipynb
```

**Train the model (reproducible)**

```bash
python train_model.py --data data/stores_sales_forecasting.csv --out models
```

This saves `models/sales_pipeline.joblib` (full preprocessing + model), `models/monthly_forecaster.joblib`, `models/metrics.json`, and test predictions.

**Run the Flask app**

```bash
cd flask_app
gunicorn --workers=4 --bind 0.0.0.0:5000 app:app
# Windows: use `python app.py` (gunicorn does not run natively on Windows)
```

**Run the Streamlit app**

```bash
cd streamlit_app
streamlit run app.py
```

**Run the dashboard**

Open `dashboard/dashboard_app.ipynb` in Jupyter and run all cells.
Note: the notebook paths were written for Google Colab (`/content/...`). Update them to `dashboard/cleaned_data.csv` when running locally.

## Known Limitations

- Small dataset (2,121 orders, 48 months), only the Furniture category, and a single store network.
- Order-level models only match a simple pricing-rule baseline.
- Monthly forecast has only 36 training months, so it cannot beat seasonal-naive reliably.
- Hyperparameters are tuned with time-aware CV on the training period only; the monthly model's regularization was compared on the test year, so treat that comparison as indicative.
- Predictions are not intervals: no uncertainty estimate yet.

## Future Work

- Add prediction intervals and a rolling-origin evaluation for the monthly forecast.
- Try XGBoost/LightGBM and compare against the current Gradient Boosting.
- Add product-level demand forecasting (quantity per product per month) and inventory optimization on top of it.
- Add tests, pinned dependency versions, and monitoring for the deployed API.

## Authors

- **[Your Name]** — add your name and links here
- Supervisor: add name here

## License

Add a license (for example MIT) before sharing the project publicly.
