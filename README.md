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

1. **Cleaning:** fill missing postal codes, drop duplicate rows, drop single-value columns, parse dates.
2. **Feature engineering:**
   - Date features: day of week, month, year, quarter, weekend flag, days to ship
   - Aggregate features per product, customer, and region
3. **EDA:** distributions, correlation heatmap, outlier box plots, category and sub-category analysis, monthly sales trend.
4. **Statistical tests:** ANOVA (sales by region and by segment) and Pearson correlation (discount vs sales).
5. **Outlier handling:** winsorization at the 5th and 95th percentiles.
6. **Modeling:** Linear Regression, Ridge, Decision Tree, Random Forest, Gradient Boosting, XGBoost, SVR, and a Voting ensemble, tuned with `GridSearchCV` (3-fold CV).
7. **Evaluation:** R², MAE, MSE, RMSE on an 80/20 train/test split (`random_state=42`).

## Results

Best tuned models on the test set (from `notebooks/forecasting_model.ipynb`):

| Model | R² | MAE | RMSE |
| --- | --- | --- | --- |
| XGBoost (tuned) | 0.9635 | 36.66 | 68.67 |
| Gradient Boosting (tuned) | 0.9594 | 41.20 | 72.42 |
| Random Forest (tuned) | 0.9333 | 50.98 | 92.78 |
| Decision Tree (tuned) | 0.8771 | 69.12 | 125.99 |
| Ridge (tuned) | 0.7382 | 119.63 | 183.88 |
| SVR (tuned) | -0.0748 | 239.49 | 372.56 |

> **Important:** these scores should be read with caution. See [Known Limitations](#known-limitations).

## Project Structure

```
Sales-Forecasting-Optimization/
├── data/
│   ├── stores_sales_forecasting.csv
│   └── output.csv
├── notebooks/
│   └── forecasting_model.ipynb      # cleaning, EDA, modeling, tuning
├── models/
│   ├── best_model.pkl
│   └── feature_encoder.pkl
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

Being transparent about the current state of the project:

- **Possible data leakage:** some aggregate features (total sales per product, customer, and region) are computed from `Sales` on the full dataset before the train/test split, and `Profit` is used as a feature. This likely makes the scores above optimistic.
- **Random split:** the train/test split is random, not time-based, so this is not a true forecasting evaluation.
- **No baseline:** results are not yet compared against a simple baseline (for example, the average sales per sub-category).
- **Encoding:** `LabelEncoder` is applied column by column without saving the encoders, so unseen categories at prediction time are not handled.
- **Environment:** some notebook paths are Colab-specific.

## Future Work

- Fix the leakage: compute aggregates from the training set only, and drop `Profit`.
- Use a time-based split (`TimeSeriesSplit`) and add lag features for real forecasting.
- Replace `LabelEncoder` with a `ColumnTransformer` + `OneHotEncoder` inside a single saved `Pipeline`.
- Add a naive baseline and report MAPE alongside RMSE.
- Add tests, pinned dependency versions, and basic monitoring for the deployed API.

## Authors

- mostafa osama — add your name and links here
- Supervisor: ahmed mostafa

























