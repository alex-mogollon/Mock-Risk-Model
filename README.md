# Multi-Asset Portfolio Risk and Analysis

A Python notebook for pricing and stress-testing a mock multi-asset portfolio (equities, ETFs, crypto, cash, and long-dated options). The portfolio's composition takes inspiration from the long AI / megacap tech + macro/inflation hedge style of portfolio that has become common among fund managers in the mid 2020s. 

---

### Mock Portfolio Holdings

- **AAPL** (Apple Inc.)
- **NVDA** (NVIDIA)
- **GOOGL** (Alphabet)
- **SNDK** (Sandisk)
- **TCEHY** (Tencent)
- **AGM** (AGM Corp)
- **AAAU** (Goldman Sachs Physical Gold ETF)
- **AAPL Dec 17, 2027 $300 Call**
- **AAPL Dec 17, 2027 $280 Put**
- **BTC** (Bitcoin)
- **Cash / SPAXX**

### Skills Covered

- Live Portfolio Valuation (`yfinance`)
- Black-Scholes Delta & Elasticity
- Empirical & Parametric VaR / CVaR
- Beta & Capture Ratios
- Tail Risk, Skewness & Kurtosis
- Adjustable Stress Testing
- Fat-tail adjusted Monte Carlos
- Correlation Matrices and Heat Maps

### Notebook Structure

1. **Live Valuation & NAV (`yfinance`):** Pulls live spot/option quotes, computes position values, weights, and total NAV.
2. **Multi-Asset Shock Scenario:** Evaluates single-day portfolio P&L under custom asset-level shocks.
3. **Black-Scholes Delta & Elasticity:** Calculates option $\Delta$ from chain IV and derives effective leverage.
4. **Historical Risk & `SPY` Beta:** Computes 18-month annualized volatility, CAPM Beta, and 95% VaR / CVaR.
5. **AAPL Spot Stress Sweep:** Reprices call/put legs across a `-35%` to `+45%` underlying shock grid.
6. **Full Tail & Capture Analytics:** Adds upside/downside capture ratios, skewness, and excess kurtosis.
7. **Student-$t$ Monte Carlo Simulation:** Runs 10,000 1-quarter paths calibrated to empirical tail moments.
8. **Correlation Matrix and Heat Map:** Computes 18-month correlations and visualizes diversification via heatmap.

## How to Run

1. **Install dependencies:**
   ```bash
   pip install numpy pandas yfinance scipy matplotlib jupyter

2. **Run the notebook:**
   Open `risk_model.ipynb.ipynb` in Jupyter, Colab, or VS Code and run all cells top-to-bottom.

---

*Disclaimer: This repository is for educational and modeling demonstration purposes only and does not constitute financial or investment advice.*
