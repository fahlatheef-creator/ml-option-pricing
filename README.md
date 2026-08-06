# ML for Finance CA2 — American Option Pricing

> *Applying machine learning to price American call options: synthetic data modelling and real-world META options chain analysis.*

**Machine Learning for Finance — National College of Ireland**
**Author:** Fahad Abdul Latheef (24322865) | **MSc FinTech**

---

## 📌 Overview

This assessment applies supervised machine learning models to two option pricing datasets:

| Dataset | Source | Task |
|---------|--------|------|
| Synthetic American Call Options | Simulated (Black-Scholes / Binomial) | Regression: predict option price from Greeks & market inputs |
| META Options Chain | Yahoo Finance (real market data) | Regression + analysis on live options data |

---

## 📊 Models Applied

| Model | Synthetic Data | META Market Data |
|-------|---------------|-----------------|
| Decision Tree Regressor | ✅ | ✅ |
| Random Forest Regressor | ✅ | ✅ |
| MLP Neural Network | ✅ | ✅ |
| Support Vector Regression (SVR) | ✅ | ✅ |

Evaluation metrics: RMSE, MAE, R²

---

## 📁 Repository Structure

```
├── ML_CA2_Complete_Code.ipynb       # Full combined analysis (both datasets, 116 cells)
├── ML_CA2_Synthetic_Data.ipynb      # Standalone: synthetic option pricing
├── ML_CA2_Market_Data.ipynb         # Standalone: META options chain analysis
├── META_options_extended.csv         # META options chain dataset (Yahoo Finance)
└── ML_CA2_Final_Report.pdf          # Full written report
```

---

## 🛠️ Tech Stack

| Component | Tools |
|-----------|-------|
| Data collection | yfinance (Yahoo Finance API) |
| Data manipulation | pandas, NumPy |
| Visualisation | matplotlib, seaborn |
| ML models | scikit-learn (Decision Tree, Random Forest, MLP, SVR) |
| Environment | Google Colaboratory, Python 3.10 |

---

## 📄 License

Academic project — National College of Ireland, MSc FinTech Machine Learning for Finance module.
