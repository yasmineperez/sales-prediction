# 📈 Sales & Demand Forecasting

> Predicting product-family sales across multiple stores using time-series feature engineering and gradient boosting — to support inventory planning and business decision-making.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EE4C2C?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-2E8B57?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-22C55E?style=flat-square)

---

## 🎯 Problem Statement

A retail chain operating across multiple stores in Ecuador needs to forecast daily product-family sales to optimize inventory, reduce stockouts, and plan promotions.

This project trains forecasting models on the **top 5 product families by total sales** across all stores, using historical sales, promotions, store metadata, holidays, and oil prices.

**Business question:** *How many units of each top-selling product family will each store sell in the next 3 months?*

---

## 📦 Dataset

**[Store Sales — Time Series Forecasting (Kaggle Competition)](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data)**

| File | Description |
|---|---|
| `train.csv` | Daily sales per store × product family |
| `stores.csv` | Store metadata (type, city, cluster) |
| `oil.csv` | Daily oil prices (Ecuador's economy is oil-dependent) |
| `holidays_events.csv` | National & regional holidays |

| | |
|---|---|
| Time range | Jan 2013 – Aug 2017 |
| Stores | 54 |
| Product families | 33 |
| Total rows (train) | ~3 million |

---

## 🔍 Project Structure

```
sales-prediction/
│
├── sales_demand_prediction.ipynb   # Full analysis notebook
├── sales_forecast_output.csv       # Model predictions export
├── README.md
│
└── img/
    ├── sales_trend.png
    ├── seasonality.png
    ├── family_sales.png
    ├── sales_vs_oil.png
    ├── model_comparison.png
    ├── actual_vs_predicted.png
    ├── scatter_actual_predicted.png
    ├── feature_importance.png
    └── forecast_by_family.png
```

---

## 🧠 Methodology

### 1. Exploratory Data Analysis
- Overall sales trend and 30-day rolling average
- Seasonality patterns: day of week and month effects
- Top product families by revenue
- Oil price correlation with total sales (external macro signal)

### 2. Time-Series Feature Engineering

> The core challenge in tabular forecasting: turning time into predictive features.

| Category | Features |
|---|---|
| **Calendar** | year, month, day, dayofweek, weekofyear, quarter |
| **Binary flags** | is_weekend, is_month_start, is_month_end, is_holiday |
| **Cyclical encoding** | month_sin/cos, dayofweek_sin/cos |
| **Lag features** | lag_7, lag_14, lag_28 (past sales at same store/family) |
| **Rolling windows** | rolling_mean/std at 7, 14, 28 days |
| **External signals** | oil price (dcoilwtico), promotions (onpromotion) |
| **Store metadata** | store type, cluster |

### 3. Train/Test Split
- ⚠️ **No random shuffle** — chronological split only, to avoid data leakage
- Test set = last 3 months of data
- Train period = `2013-01-29` to `2017-05-15`
- Test period = `2017-05-16` to `2017-08-15`

### 4. Models Compared

| Model | Notes |
|---|---|
| Ridge Regression | Linear baseline |
| Random Forest | Tree ensemble, no boosting |
| XGBoost | Gradient boosting, regularized |
| **LightGBM** | Best overall performer in this notebook ✅ |

### 5. Evaluation Metrics

| Metric | Meaning |
|---|---|
| **MAE** | Average absolute error in sales units — most interpretable |
| **RMSE** | Penalizes large errors more — important for stockout risk |
| **MAPE** | Relative error % — comparable across product families |

---

## 📊 Key Results

| Model | MAE | RMSE | MAPE |
|---|---|---|---|
| Ridge Regression | 348.82 | 642.57 | 17.73% |
| Random Forest | 297.59 | 584.66 | 13.46% |
| XGBoost | 296.35 | 562.45 | 13.58% |
| **LightGBM** | **293.87** | **560.43** | **13.56%** ✅ |

### 🔑 Most Predictive Features
1. `day` — day-of-month structure was the strongest splitter in the fitted model
2. `dcoilwtico` — oil price added meaningful external signal
3. `weekofyear` — annual calendar position mattered
4. `lag_7` — demand from one week earlier captured weekly repetition
5. `rolling_mean_7` — short-term local trend improved forecasts

---

## 💡 Business Insights & Applications

| Application | How the model helps |
|---|---|
| **Inventory planning** | Predict demand 2-4 weeks ahead to set reorder points |
| **Promotion scheduling** | Identify low-demand periods to plan discount campaigns |
| **Budget forecasting** | Aggregate predictions to monthly revenue per store |
| **Supply chain** | Optimize order quantities per family, reducing waste |

---

## 🚀 How to Run

```bash
git clone https://github.com/yasmineperez/sales-demand-prediction.git
cd sales-prediction

pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm jupyter

mkdir img
jupyter notebook sales_demand_prediction.ipynb
```

---

## 📚 Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
lightgbm
jupyter
```

---

## 👩‍💻 Author

**Yasmine Pérez** — Computer Engineer, USM Chile  
[LinkedIn](https://www.linkedin.com/in/yasmine-perez-97b233292/) · [GitHub](https://github.com/yasmineperez)

---

*Part of my [Data Science Portfolio](https://github.com/yasmineperez)*
