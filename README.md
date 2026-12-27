# Multi-Asset Portfolio Analysis

A Python analysis comparing four monthly-rebalanced portfolio allocations across Indian equity, government securities and gold from December 2014 to December 2025.

![Growth of Rs 100](outputs/charts/growth_of_100.png)

## Assets

- Equity: NIFTY 50 Total Returns Index
- Government securities: NIFTY Composite G-Sec Total Returns Index
- Gold: Nippon India ETF Gold BeES NAV, adjusted for the December 2019 unit split

## Portfolios compared

1. Equal weight: 33.3% Equity / 33.3% G-Sec / 33.3% Gold
2. Growth: 60% Equity / 30% G-Sec / 10% Gold
3. Balanced: 40% Equity / 40% G-Sec / 20% Gold
4. Simplified risk parity using inverse-volatility weights: 15.32% Equity / 66.66% G-Sec / 18.02% Gold

## Key results

| Portfolio | Final value of Rs 100 | CAGR | Volatility | Sharpe ratio | Maximum drawdown |
|---|---:|---:|---:|---:|---:|
| Equal weight | 348.69 | 12.02% | 6.51% | 0.86 | -6.34% |
| Growth 60/30/10 | 333.14 | 11.56% | 9.46% | 0.57 | -15.88% |
| Balanced 40/40/20 | 326.41 | 11.35% | 6.68% | 0.75 | -8.86% |
| Risk parity | 279.58 | 9.80% | 4.15% | 0.84 | -3.30% |

The Sharpe ratio assumes a 6% annual risk-free rate.

## Risk analysis

The notebook also calculates asset correlations, monthly 95% Value at Risk, Expected Shortfall and three hypothetical stress scenarios: an equity crash, rising interest rates and a broad market fall.

## How to run

1. Open `multi_asset_portfolio_analysis.ipynb` in Jupyter or VS Code.
2. Select a Python environment with `pandas`, `numpy` and `matplotlib` installed.
3. Run all cells from top to bottom.

Input files are in `data/`. Generated tables and charts are saved in `outputs/`.

## Limitations

Results are historical and do not predict future returns. They exclude transaction costs, taxes, slippage and tracking error, assume monthly rebalancing, use a fixed 6% risk-free rate for Sharpe ratios, and use simplified inverse-volatility risk parity rather than full risk-contribution optimisation.

This project is for education and portfolio research, not investment advice.
