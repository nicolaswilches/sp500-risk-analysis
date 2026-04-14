# S&P 500 Risk Analysis

Time series modeling and risk analysis of the S&P 500 index (^GSPC) — volatility clustering, GARCH models, Value-at-Risk.

## Notebooks

- `notebooks/sp500_analysis.ipynb` — main analysis: returns, stationarity, SARIMAX, diagnostics
- `notebooks/sp500_risk_modeling.ipynb` — volatility & tail risk: ARCH/GARCH, VaR, Ljung–Box, backtesting

Data is pulled live via `yfinance` (no local data files).

## Methods

- ADF stationarity tests, ACF/PACF
- ARIMA / SARIMAX fitting
- GARCH volatility modeling (`arch` library)
- Parametric and historical Value-at-Risk
- Ljung–Box and ARCH LM diagnostics
- Student-t vs Normal innovations, QQ plots

## Layout

```
.
├── notebooks/
│   ├── sp500_analysis.ipynb
│   └── sp500_risk_modeling.ipynb
├── requirements.txt
└── .gitignore
```

## Running

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/sp500_analysis.ipynb
```
