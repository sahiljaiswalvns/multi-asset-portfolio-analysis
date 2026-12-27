# Multi-Asset Portfolio Construction and Optimisation

A Python and Excel research project comparing portfolio construction methods across Indian equity, government securities and gold.

## Assets

- **Equity:** NIFTY 50 Total Returns Index
- **Government securities:** NIFTY Composite G-Sec Total Returns Index
- **Gold:** Nippon India ETF Gold BeES NAV adjusted for the December 2019 split

Month-end data covers December 2014 to December 2025, producing 132 monthly returns.

## What the project does

1. Prepares and validates month-end asset data.
2. Analyses return, volatility, correlation, Sharpe ratio, drawdown, VaR, Expected Shortfall and stress scenarios.
3. Builds constrained Mean-Variance portfolios and an efficient frontier.
4. Builds full equal-risk-contribution Risk Parity portfolios.
5. Builds a Black-Litterman portfolio from a strategic 60/30/10 reference and an illustrative investor view.
6. Backtests three models with monthly, quarterly and annual rebalancing using rolling 36-month estimation windows, drifted weights, turnover and transaction costs.
7. Tests sensitivity to transaction costs, estimation windows and covariance shrinkage, and attributes portfolio risk by asset.

## Key findings

- Risk Parity with annual rebalancing had the highest Sharpe ratio among the nine model strategies: **1.03**.
- Black-Litterman with quarterly rebalancing had the highest model net CAGR: **11.93%**, with higher volatility and drawdown.
- The strategic 60/30/10 benchmark grew faster but had about **10% volatility** and roughly **15% maximum drawdown**.
- Even at triple transaction costs, Risk Parity annual Sharpe remained about **1.02**.
- A 60/30/10 capital allocation produced about **98.5% of portfolio risk from Equity**, showing why capital weights and risk weights must be analysed separately.

![Backtest growth and drawdown](outputs/charts/backtest_growth_drawdown.png)

## Main files

- `multi_asset_portfolio_complete.ipynb` — complete single-notebook workflow
- `multi_asset_portfolio_dashboard.xlsx` — nine-sheet Excel dashboard
- `multi_asset_portfolio_research_report.pdf` — research report
- `data/` — input data
- `outputs/` — generated tables and charts

## How to run

```bash
pip install -r requirements.txt
```

Open `multi_asset_portfolio_complete.ipynb` in Jupyter or VS Code and run all cells from the top.

## Assumptions and limitations

- Constraints: Equity 0-70%, G-Sec 0-70%, Gold 0-20%.
- Risk-free rate: 6% per annum.
- Transaction costs: Equity 10 bps, G-Sec 5 bps, Gold 10 bps on traded weight.
- Black-Litterman uses a strategic reference portfolio, not a true market portfolio, and an illustrative view.
- Historical results exclude taxes, tracking error and market impact and are not investment advice.
