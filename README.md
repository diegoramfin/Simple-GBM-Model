# Geometric Brownian Motion Monte Carlo Simulator

Calibrates GBM drift and volatility from price history, simulates thousands of paths, and reports the forecast distribution with VaR, CVaR and probability of profit, for one stock or a basket.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Simple-GBM-Model/blob/main/GBM_Model.ipynb)

## Data

Two years of daily prices from Yahoo Finance, pulled at run time.

## What is inside

- Annualized drift and volatility from daily log returns
- Euler simulation of `dS = μS dt + σS dW` at daily steps
- Risk metrics: expected return, volatility, Sharpe, 5% VaR and CVaR, skew, kurtosis, probability of profit
- Four-panel charts: sample paths, terminal distribution, 50% and 90% bands, metric bars
- Multi-stock comparison and a CSV export per ticker

## Results from the saved run

- Six-month outlook from the saved run: AAPL 21.1% volatility and 63.0% probability of profit; MSFT 17.8% and 74.5%.

## Running it

Open the notebook in Colab and run all cells; change `tickers`, `forecast` and `sims` in the last cell. It needs `yfinance`, `numpy`, `pandas` and `matplotlib`.

## Known limitations

- μ is the mean log return, but the simulation uses it as the arithmetic drift, which understates expected growth by σ²/2. Using the exact solution `S·exp((μ − σ²/2)dt + σ dW)` with μ = mean log return + σ²/2 would be consistent.
- Historical drift from two years of data is a noisy estimate of future returns.
- The "max drawdown" metric is the worst terminal return, not a path drawdown.
- Sharpe ignores the risk-free rate.

## License

MIT
