# Walmart Store Sales Demand Forecasting

**Stack:** Python, ARIMA, Prophet, XGBoost, Pandas, Matplotlib  
**Domain:** Retail Supply Chain, Demand Planning  
**Dataset:** Walmart Store Sales Forecasting (Kaggle) — 45 stores, 99 departments, 421,570 weekly records

---

## What this project does

Builds a weekly demand forecasting pipeline for Walmart stores and evaluates three models on identical holdout data. The goal is to identify the best model for inventory planning and understand what actually drives demand week to week.

---

## Results

| Model | MAPE | MAE |
|-------|------|-----|
| XGBoost | 6.15% | $1,404 |
| ARIMA(1,1,1) | 7.88% | $1,814 |
| Prophet | 8.66% | $1,839 |

XGBoost outperforms both statistical models by 22-29% by leveraging demand momentum features alongside macroeconomic signals.

---

## Key findings

- Last week's sales (35% feature importance) is the strongest demand predictor, stronger than seasonality or any macroeconomic variable
- Type B stores show the highest holiday sales lift (9.8%) vs Type A (6.4%) and Type C (0.2%)
- Peak demand week is consistently Christmas, running 72% above the weekly average
- Macroeconomic variables have near-zero impact on staple department demand

---

## Notebook structure

1. Data loading and merging
2. EDA: sales trends, holiday impact, store type analysis
3. Feature engineering: lag features, rolling averages, markdown aggregation
4. Model training: ARIMA, Prophet, XGBoost on Store 1 Dept 1
5. Model comparison on identical 8-week holdout
6. Scenario analysis: fuel spike +20%, unemployment +15%
7. Business recommendation written for a supply chain planning manager

---

## Business recommendation summary

Deploy XGBoost for weekly inventory planning. Set reorder triggers on rolling 4-week actuals, concentrate holiday buffer stock in Type B stores, and lock in Christmas week supplier commitments 6 weeks out.
