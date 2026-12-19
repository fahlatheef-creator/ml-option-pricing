# Machine Learning for American Option Pricing and Implied Volatility Prediction

Can a trained model replace a slow option pricing method, and does it still work on real market data? Solo project, MSc FinTech, National College of Ireland, April 2026.

## 1. Copying a pricing model

**Data:** 31,173 synthetic American call options priced with a binomial tree.

| Model | Mean absolute error | R² |
|---|---|---|
| Support vector regression | 0.068 | 0.9999 |
| MLP (scikit-learn) | 0.094 | 0.9999 |
| Neural network (Keras) | 0.122 | 0.9998 |
| Gradient Boosting (tuned) | 0.445 | 0.9969 |
| Random Forest (tuned) | 0.557 | 0.9938 |
| Black-Scholes (baseline) | 0.628 | 0.9831 |
| Linear regression | 2.483 | 0.9138 |

Black-Scholes prices European options, so it is only a simple baseline here. The scores are high because the data is synthetic: the models are learning a known formula, not a market.

## 2. Real market data

**Data:** 5,234 META option contracts from Yahoo Finance.

| Target | Best model | R² |
|---|---|---|
| Implied volatility | Gradient Boosting (tuned) | 0.938 |
| Bid-ask spread | Random Forest | 0.935 |

On real, noisy data the ranking changed. Tree models beat support vector regression, which had won on the synthetic data.

## Files

| File | Contents |
|---|---|
| `ML_CA2_Complete_Code.ipynb` | Both parts together |
| `ML_CA2_Synthetic_Data.ipynb` | Part 1 only |
| `ML_CA2_Market_Data.ipynb` | Part 2 only |
| `META_options_extended.csv` | META option contracts |
| `ML_CA2_Report_p4-13.pdf` | Written report |

**Tools:** Python, pandas, scikit-learn, TensorFlow/Keras, SHAP, yfinance
