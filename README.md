# 10-Year Stock Scenario Forecast
 
A Monte Carlo notebook that estimates the range of possible prices for **NVDA, AVGO, MU, AMZN and TSLA** at **2, 4, 6, 8 and 10 years** from today, and backtests whether its ranges have been well calibrated.
 
> **This is a scenario model, not a prediction.** No model can forecast a single 10-year price. The output is a *range* of outcomes given explicit assumptions. Nothing here is investment advice.
 
## What it does
 
1. Downloads each stock's full price history from Yahoo Finance (`yfinance`) and keeps the dates all five have in common.
2. Estimates each stock's volatility and growth. Growth is an adjustable assumption blended toward a long-run market return, so the model does not simply extrapolate the last decade's winners.
3. Simulates 4,000 possible 10-year paths per stock by resampling real historical returns in 21-day blocks. This preserves fat tails, volatility clustering and the way the stocks fall together.
4. Plots a fan chart per stock (median, 25-75% and 10-90% bands, log scale) and tabulates the price range, implied annual return and probability of ending below today's price at each checkpoint.
5. Backtests the method: at past dates it forecasts the next 2 years using only data available then, and checks how often reality landed inside the predicted 80% range.
 
## Why not a neural network?
 
An earlier version used an LSTM for 30-day forecasts. A 10-year-ahead target needs 10 years of future data per training example, so even 15+ years of history provides only a handful of independent samples. A neural net would memorise them rather than learn. A simulation that is honest about uncertainty is the better tool at this horizon.
 
## Files
 
| File | Description |
|---|---|
| `10yr_stock_pred.ipynb` | The notebook (run top to bottom) |
| `README.md` | This file |
 
## Requirements
 
- Python 3.9+
- `yfinance`, `pandas`, `numpy`, `matplotlib`
- Internet access (to download prices)
 
## How to run
 
**Google Colab (easiest):** upload the notebook, then *Runtime > Run all*. The first cell installs `yfinance`.
 
**Locally:**
```bash
pip install yfinance pandas numpy matplotlib jupyter
jupyter notebook 5YrPred_10yr_scenarios.ipynb
```
 
## Settings you can change
 
These are in the second code cell:
 
| Setting | Default | Meaning |
|---|---|---|
| `TICKERS` | NVDA, AVGO, MU, AMZN, TSLA | Stocks to simulate |
| `YEARS` | 2, 4, 6, 8, 10 | Forecast checkpoints |
| `ANNUAL_RETURN_ASSUMP` | 0.10 | Long-run expected annual return (arithmetic) |
| `HIST_WEIGHT` | 0.20 | 0 = ignore each stock's own history, 1 = fully trust it |
| `BLOCK` | 21 | Bootstrap block length in trading days |
| `N_PATHS` | 4000 | Simulated paths per stock |
 
The medians depend heavily on the first two assumptions. Try `HIST_WEIGHT = 0` and `1` to compare a cautious and an optimistic view.
 
## Sample results
 
From one run (figures are approximate and change as new data arrives):
 
- **Medians:** NVDA, AVGO and AMZN end around 2.2x-2.3x today's price at 10 years. MU and TSLA end near 1.4x, because very volatile stocks have a median outcome well below their average outcome (volatility drag), offset by very long upside tails.
- **Downside:** the 10th-percentile outcome is roughly 60% to 85% below today's price for NVDA, MU and TSLA.
- **Backtest calibration:** only 66% of real two-year outcomes fell inside the predicted 80% range, 32% finished above it, and 2% below. NVDA was most underestimated (47% inside) and AMZN best calibrated (71%).
 
**Interpretation:** the ranges have been too pessimistic for these stocks. The growth assumption is deliberately conservative, and these five were selected because they were exceptional winners. Read the medians as a cautious baseline, not a central forecast.
 
## Limitations
 
- **Hindsight selection:** the tickers were chosen as past winners, so the backtest is the hardest possible test of a conservative method.
- **Small effective sample:** backtest windows overlap heavily and cover mostly a rising market, so the backtest is a rough check, not proof.
- **Assumption-driven:** the median is largely set by `ANNUAL_RETURN_ASSUMP` and `HIST_WEIGHT`.
- **Unmodelled risks:** company-specific collapse or takeover, regulatory and technology shifts, and changes in interest rates.
- **Data:** Yahoo Finance data can contain gaps or errors; check the last few rows of the downloaded prices before relying on the output.
 
## Possible extensions
 
- Sweep `HIST_WEIGHT` and `ANNUAL_RETURN_ASSUMP` in the backtest to find the best-calibrated setting.
- Add a control group of ordinary stocks (for example SPY, KO, JNJ) to check whether the method is biased only for winners.
- Add market context (interest rates, VIX) to the volatility estimate.
 
## Disclaimer
 
This project is for education and research. It is not financial advice, and past performance and simulated ranges do not guarantee future results.
 
