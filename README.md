# Indian Stock Portfolio Optimizer & Monte Carlo VaR

A Python project that builds a **Minimum-Variance Portfolio** across 5 NSE stocks (`HDFCBANK.NS`, `ITC.NS`, `RELIANCE.NS`, `SUNPHARMA.NS`, `TCS.NS`) using historical data from 2023–2025, evaluates it out-of-sample against an Equal-Weight benchmark, and estimates 1-day 95% Value at Risk (VaR) via Monte Carlo simulation.

## Methodology
1. **Data:** 3 years of daily adjusted closing prices (740 trading days) via `yfinance`.
2. **Train/Test Split:** First 2 years used to estimate the covariance matrix and optimize weights; final year held out for out-of-sample testing.
3. **Optimization:** Minimized portfolio variance ($w^T \Sigma w$) using `scipy.optimize.minimize` (SLSQP) with no short selling ($0 \le w_i \le 1$, $\sum w_i = 1$).
4. **Risk Estimation:** 100,000 Monte Carlo draws from a multivariate normal distribution parameterized by training-period mean and covariance.

## Optimal Weights (Min-Variance)
| Stock | Min-Var Weight | Equal Weight |
|---|---|---|
| SUNPHARMA.NS | 28.63% | 20.00% |
| ITC.NS | 24.52% | 20.00% |
| HDFCBANK.NS | 21.93% | 20.00% |
| TCS.NS | 19.41% | 20.00% |
| RELIANCE.NS | 5.52% | 20.00% |

## Out-of-Sample Results (Year 3)
| Portfolio | Annual Return | Annual Volatility | Sharpe (rf=0) |
|---|---|---|---|
| Min-Variance (Optimized) | -4.31% | 11.17% | -0.39 |
| Equal-Weight Benchmark | 0.05% | 11.54% | 0.00 |

- **Monte Carlo 1-Day 95% VaR:** 1.06% (≈ ₹1,056 on a ₹1,00,000 portfolio)

## Key Takeaway
The optimizer successfully lowered out-of-sample volatility (11.17% vs. 11.54%), even though it trailed the equal-weight benchmark on return. This highlights estimation risk and the difference between variance minimization and return prediction.

![Portfolio Results](portfolio_results.png)
