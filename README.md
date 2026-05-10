# step2ML
ML-Based Stock Trading Strategy with Periodic Retraining
An intelligent trading system that uses a Random Forest classifier to predict next-day price direction for AAPL stock (2006–2017 data). The model is retrained every 5 trading days on all available historical data up to the current date – ensuring no data leakage while adapting to changing market conditions.

Key Features
20+ Technical Indicators – SMA, EMA, MACD, RSI, Bollinger Bands, Stochastic, Volatility, Volume ratios, Momentum, ROC, and lagged returns.

Periodic Retraining – Model rebuilds from scratch every 5 days using all past data (including earlier test days) to stay current.

Risk Management – Dynamic stop-loss (3%) and take-profit (5%) with ATR‑based adjustments.

Interactive GUI – Built with Tkinter: select date ranges, view trade tables, see equity curves, and generate 50‑day price forecasts.

Future Trend Prediction – Recursive Random Forest regressor to visualize the next 50 days with confidence bands, support, and resistance levels.

No Data Leakage – At each prediction step, the model only uses information available before that day.

How It Works
Feature Engineering – Computes over 20 lagged and technical features.

Labeling – 1 if tomorrow's close > today's close, else 0.

Training – Random Forest (150 trees, max depth 10) trained on all data before the current day.

Signal Generation – Buy when predicted probability > 0.55 and no position; sell when probability < 0.45 and holding.

Backtesting – Simulated trading with $100 initial capital, recording every trade and equity curve.

Results Snapshot
The strategy typically generates dozens of trades over a 2‑year test period, with a win rate around 50‑60% and positive total return under favorable market conditions. (Actual performance depends on the selected date range.)

Technologies
Python 3

pandas, numpy, scikit‑learn

matplotlib, tkinter
