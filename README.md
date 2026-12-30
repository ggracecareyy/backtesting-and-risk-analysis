# Backtesting and Risk Analysis

### Project Overview

This project investigates the performance of five major US-listed technology companies (Apple, Amazon, Alphabet, Microsoft and NVIDIA) using Python and five years of historical stock market data.

The aim was to develop and backtest a moving average momentum trading strategy and compare its performance against a traditional buy and hold strategy.

### Methodology
The project uses Python, pandas, NumPy and Matplotlib to:
- Retrieve and analyse historical stock market data 
- Calculate daily returns, annualised returns and volatility 
- Calculate Sharpe ratios to assess risk adjusted performance 
- Examine correlations between the five stocks 
- Develop a moving average momentum strategy using 20 day and 50 day moving averages 
- Incorporate a one day signal lag to avoid look ahead bias 
- Include transaction costs of 0.1% when entering or exiting positions 
- Compare the momentum strategy against a buy and hold benchmark 
- Evaluate maximum drawdowns to assess downside risk 

### Key Findings
- Buy and hold achieved higher annualised returns and Sharpe ratios across all five stocks 
- The momentum strategy had lower volatility for every stock 
- The momentum strategy produced smaller maximum drawdowns in four out of five cases 
- Amazon experienced the largest improvement in maximum drawdown, decreasing from 51.98% to 34.45%.

### Tools and Libraries
- Python
- pandas
- NumPy
- Matplotlib
- yfinance
- Google Colab

### Limitations
The analysis covers only five technology stocks over one historical period.  Transaction costs were included for the momentum strategy but not separately applied to the buy and hold benchmark.  Results are historical and do not guarantee future performance.  
