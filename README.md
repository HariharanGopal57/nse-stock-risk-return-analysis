## Project Overview
This project analyses risk and return of 5 selected NSE stocks and compares them with NIFTY 50 index for the period 2020 to 2025 using Python.

## Stocks Selected
- Reliance Industries (RELIANCE.NS)
- Tata Consultancy Services (TCS.NS)
- Infosys (INFY.NS)
- HDFC Bank (HDFCBANK.NS)
- Titan Company (TITAN.NS)
- Benchmark: NIFTY 50 (^NSEI)

## Objective
- Calculate annual return of selected stocks
- Measure risk using standard deviation
- Compare stocks using Sharpe Ratio
- Calculate Beta against NIFTY 50
- Identify best risk-adjusted stock

## Tools Used
- Python
- Pandas
- NumPy
- yfinance
- Matplotlib

## Methodology
- Data collected from Yahoo Finance using yfinance library
- Period: 01-01-2020 to 31-12-2025
- Total trading days: 1564
- Daily Return = Percentage change in closing price
- Annual Return = Mean Daily Return x 252
- Annual Risk = Standard Deviation x sqrt(252)
- Sharpe Ratio = Annual Return / Annual Risk

## Results

| Stock | Annual Return (%) | Annual Risk (%) | Sharpe Ratio | Beta |
|---|---|---|---|---|
| Titan | 25.86 | 27.72 | 0.93 | 0.90 |
| Reliance | 16.00 | 28.17 | 0.57 | 1.10 |
| Infosys | 13.70 | 26.42 | 0.52 | 0.90 |
| NIFTY 50 | 12.71 | 18.12 | 0.70 | 1.00 |
| TCS | 7.45 | 23.56 | 0.32 | 0.76 |
| HDFC Bank | 7.39 | 25.18 | 0.29 | 1.08 |

## Key Findings
- Titan gave highest return and highest Sharpe Ratio
- Reliance gave good return but highest risk
- Infosys performed slightly better than NIFTY 50
- TCS and HDFC Bank underperformed the market
- NIFTY 50 had lowest risk due to diversification

## Conclusion
Titan is the best risk-adjusted stock in this study. Investors should consider both risk and return, not return alone.

## Author
G. Hariharan
