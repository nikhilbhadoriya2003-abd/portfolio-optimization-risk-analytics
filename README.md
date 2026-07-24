# 📈 # 📈 Portfolio Optimization & Risk Analytics using Modern Portfolio Theory

## Overview

This project develops a quantitative portfolio optimization framework using **Modern Portfolio Theory (MPT)** in Python. Using historical market data from Yahoo Finance, the project constructs an optimized equity portfolio from a diversified universe of large-cap U.S. companies while balancing expected return and investment risk.

The project identifies the **Maximum Sharpe Ratio Portfolio** and **Minimum Variance Portfolio**, compares portfolio performance against the **S&P 500 Index**, and evaluates portfolio risk using multiple financial performance metrics.

---

## Objectives

- Build an optimized investment portfolio using Modern Portfolio Theory.
- Analyze relationships between assets through correlation and covariance.
- Generate the Efficient Frontier using Monte Carlo portfolio simulation.
- Identify portfolios with the highest risk-adjusted return.
- Evaluate portfolio performance using industry-standard risk measures.
- Compare optimized portfolio performance with the S&P 500 benchmark.

---

## Features

- Historical stock price collection using Yahoo Finance
- Daily logarithmic return calculation
- Correlation Matrix
- Covariance Matrix
- Monte Carlo Portfolio Simulation
- Efficient Frontier
- Maximum Sharpe Ratio Portfolio
- Minimum Variance Portfolio
- Optimal Portfolio Allocation
- Portfolio Growth Analysis
- Rolling Volatility Analysis
- Maximum Drawdown Analysis
- Value at Risk (VaR)
- Conditional Value at Risk (CVaR)
- Beta Calculation
- Alpha Calculation
- Treynor Ratio
- Executive Summary Dashboard
- CSV Export
- High-resolution Chart Export

---

## Investment Universe

The optimized portfolio consists of the following ten diversified U.S. large-cap companies:

| Company | Sector |
|----------|----------------------|
| Apple | Technology |
| NVIDIA | Semiconductors |
| JPMorgan Chase | Financial Services |
| Johnson & Johnson | Healthcare |
| Coca-Cola | Consumer Staples |
| Walmart | Consumer Defensive |
| Exxon Mobil | Energy |
| Caterpillar | Industrials |
| NextEra Energy | Utilities |
| Lockheed Martin | Aerospace & Defense |

Benchmark:
- S&P 500 Index (^GSPC)

Time Horizon:
- Rolling 5-Year Historical Data

---

## Methodology

The project follows the Markowitz Mean-Variance Optimization framework.

Workflow:

1. Collect historical adjusted closing prices from Yahoo Finance.
2. Compute daily logarithmic returns.
3. Estimate annualized expected returns.
4. Calculate annualized covariance matrix.
5. Generate thousands of random portfolio combinations.
6. Compute expected portfolio return and volatility.
7. Calculate Sharpe Ratio for every portfolio.
8. Identify:
   - Maximum Sharpe Portfolio
   - Minimum Variance Portfolio
9. Compare optimized portfolio performance with the S&P 500.
10. Evaluate portfolio risk using multiple performance measures.

---

## Risk Metrics Used

- Annual Return
- Annual Volatility
- Sharpe Ratio
- Sortino Ratio
- Beta
- Alpha
- Treynor Ratio
- Maximum Drawdown
- Value at Risk (VaR)
- Conditional Value at Risk (CVaR)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- yFinance
- Jupyter Notebook

---

## Project Structure

```text
Portfolio Analytics & Risk Intelligence Platform
│
├── Portfolio_Optimization.ipynb
├── README.md
├── requirements.txt
│
├── Charts
│   ├── Correlation_Heatmap.png
│   ├── Covariance_Heatmap.png
│   ├── Efficient_Frontier.png
│   ├── Portfolio_Growth.png
│   ├── Portfolio_Allocation.png
│   ├── Drawdown.png
│
├── Outputs
│   ├── Executive_Summary.csv
│   ├── Optimal_Allocation.csv
```

---

## Sample Outputs

The project generates:

- Correlation Heatmap
- Covariance Heatmap
- Efficient Frontier
- Portfolio Allocation Chart
- Portfolio Growth Visualization
- Drawdown Analysis
- Executive Summary Report

---

## Key Learnings

Through this project I gained practical experience in:

- Portfolio Optimization
- Modern Portfolio Theory
- Financial Risk Analytics
- Quantitative Investment Analysis
- Python for Finance
- Financial Data Visualization
- Performance Measurement
- Benchmark Analysis

---

## Future Enhancements

Potential future improvements include:

- Portfolio Rebalancing Strategies
- Transaction Cost Analysis
- Black-Litterman Portfolio Model
- Multi-Factor Risk Models
- Interactive Dashboard using Streamlit

---

## Author

**Nikhil Bhadoriya**

MBA Candidate | Finance Major

IFMR Graduate School of Business, Krea University

Interested in:
- Investment Research
- Portfolio Management
- Financial Analytics
- Risk Management
- Quantitative Finance
