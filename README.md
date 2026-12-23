# Robo-Advisor-Portfolio-Optimization
Robo-advisor portfolios for three risk profiles, with Sharpe ratio analysis and rebalancing in Python.

Builds portfolios for three client risk profiles using 5 years of Indian market ETF and index data.

| Portfolio | Expected return | Volatility | Sharpe ratio |
|---|---|---|---|
| Aggressive | 13.55% | 12.02% | 0.63 |
| Moderate | 11.61% | 8.62% | 0.65 |
| Conservative | 10.95% | 6.88% | 0.72 |

The risk-free rate is assumed to be 6%. The portfolio weights are preset, not mathematically optimized.

## Tools
Python, yfinance, pandas, NumPy, Matplotlib, Seaborn
