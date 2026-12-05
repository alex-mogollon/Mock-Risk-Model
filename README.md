# Multi-Asset Portfolio Risk & Options Model

A Python notebook for pricing and stress-testing a mock multi-asset portfolio (equities, ETFs, crypto, cash, and long-dated options). It pulls live market data, prices options with a tweaked Black-Scholes formula, runs market shock scenarios, and simulates forward portfolio outcomes using Monte Carlo simulations. The holdings take inspiration from the long AI / megacap tech + macro/inflation hedge style of portfolio that has become common among fund managers in the mid 2020s.

---

## Topics Covered

- Live Portfolio Valuation (`yfinance`)
- Black-Scholes Delta & Elasticity
- Intrinsic-Floored Option Repricing
- Empirical & Parametric VaR / CVaR
- CAPM Beta & Capture Ratios
- Tail Risk, Skewness & Kurtosis
- Adjustable Stress Testing
- Fat-tail adjusted Monte Carlo

## Notebook Structure

1. **Live Valuation & NAV (`yfinance`):** Pulls live spot/option quotes, computes position values, weights, and total NAV.
2. **Multi-Asset Shock Scenario:** Evaluates single-day portfolio P&L under custom asset-level shocks.
3. **Black-Scholes Delta & Elasticity:** Calculates option $\Delta$ from chain IV and derives effective leverage.
4. **Historical Risk & `SPY` Beta:** Computes 18-month annualized volatility, CAPM Beta, and 95% VaR / CVaR.
5. **AAPL Spot Stress Sweep:** Reprices call/put legs across a `-35%` to `+45%` underlying shock grid.
6. **Full Tail & Capture Analytics:** Adds upside/downside capture ratios, skewness, and excess kurtosis.
7. **Student-$t$ Monte Carlo Simulation:** Runs 10,000 1-quarter paths calibrated to empirical tail moments.

---

## How to Run

1. **Install dependencies:**
   ```bash
   pip install numpy pandas yfinance scipy matplotlib jupyter

2. **Run the notebook:**
   Open `risk_model.ipynb.ipynb` in Jupyter, Colab, or VS Code and run all cells top-to-bottom.

---

*Disclaimer: This repository is for educational and modeling demonstration purposes only and does not constitute financial or investment advice.*
