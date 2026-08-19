# Algorithmic Trading Model

A machine learning project that predicts the 5-day direction of **Reliance Industries (RELIANCE.NS)** using historical stock data and technical indicators.

## What I did

* Collected historical stock data using `yfinance`
* Created features such as RSI, MACD, moving averages, volatility and volume indicators
* Used **XGBoost** for prediction
* Used `TimeSeriesSplit` and `RandomizedSearchCV` for model tuning
* Generated long/short trading signals based on model confidence
* Built a simple backtesting strategy

## Results

Tested on data from **2021–2023** after training on data from **2011–2020**.

* F1 Score: **0.585**
* Total Return: **24.72%**
* Sharpe Ratio: **0.93**
* Number of Trades: **115**
* Win Rate: **50.43%**

Starting capital: **₹10,00,000**

## Tech Used

Python, Pandas, NumPy, Scikit-learn, XGBoost, yfinance, Matplotlib

## Note

This is a learning/research project based on historical data. The backtest does not include things like transaction costs and slippage, so the results should not be considered real-world trading returns.
