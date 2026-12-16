# Risk Analysis and Portfolio Optimiser

Risk and return analysis of a basket of eight large-cap Indian stocks against the Nifty 50, followed by a Markowitz portfolio optimiser. Built with Python (NumPy, Pandas, Matplotlib).

## Status

| Part | Status |
|---|---|
| **Project 5: Risk and return analysis** | Complete |
| Project 8: Portfolio optimiser (efficient frontier) | In progress |

This README covers Project 5.

## Stocks analysed

| Stock | Yahoo ticker | Sector | Why chosen |
|---|---|---|---|
| Nestle India | NESTLEIND.NS | FMCG | Defensive consumer staples business with stable demand |
| Asian Paints | ASIANPAINT.NS | Consumer Durables | Market leader in paints, linked to housing and consumption |
| Cipla Ltd. | CIPLA.NS | Pharmaceuticals | Healthcare exposure, less tied to the economic cycle |
| Eternal Ltd. | ETERNAL.NS | Consumer Services | High-growth, new-age consumer internet business |
| Power Grid Corporation of India | POWERGRID.NS | Power | Regulated, utility-like returns with steady cash flows |
| Tata Consultancy Services | TCS.NS | Information Technology | Large IT exporter, driven by global demand and the rupee |
| Bajaj Finance Ltd. | BAJFINANCE.NS | Financial Services (NBFC) | Lending business, sensitive to interest rates and credit cycles |
| Adani Enterprises Ltd. | ADANIENT.NS | Metals and Mining | Cyclical, high-volatility conglomerate for contrast |

**Benchmark:** Nifty 50 index (`^NSEI`)

The stocks come from eight different sectors, so the basket covers a range of risk levels and correlations.

## Data

- **Source:** Yahoo Finance, downloaded with the `yfinance` library
- **Prices:** daily adjusted close (adjusted for splits and dividends)
- **Period:** 13 December 2021 to 11 December 2026
- **Risk-free rate:** 6.96%, the average monthly India 10-year government bond yield from December 2021 to October 2026 (FRED series `INDIRLTLT01STM`; FRED had not yet published November and December 2026)

## Method

All metrics are computed from **daily simple returns** (`pct_change()`).

| Metric | How it is calculated |
|---|---|
| Annual return (arithmetic) | mean daily return x 252 |
| CAGR | (final price / start price) ^ (252 / number of days) - 1 |
| Annual volatility | standard deviation of daily returns x sqrt(252) |
| Sharpe ratio | (annual return - risk-free rate) / annual volatility |
| Maximum drawdown | worst fall from a running peak: min( price / running max - 1 ) |
| Beta | covariance of stock with Nifty / variance of Nifty |
| Correlation and covariance | from daily returns; covariance annualised by x 252 |
| Rolling volatility | 60-day rolling standard deviation x sqrt(252) |

252 is used as the conventional number of trading days per year. Standard deviation and covariance use the sample (n - 1) version.

## Results

Sorted by Sharpe ratio. Volatility, returns and drawdown are in percent.

| Stock | Ann. return (arithmetic) | CAGR | Ann. volatility | Sharpe | Max drawdown | Beta |
|---|---|---|---|---|---|---|
| Eternal | 32.6 | 25.0 | 45.5 | 0.56 | -70.8 | 1.322977 |
| Power Grid | 19.7 | 18.0 | 25.0 | 0.51 | -29.6 | 0.755729 |
| Cipla | 14.5 | 12.7 | 22.4 | 0.33 | -28.3 | 0.456009  |
| Adani Enterprises | 19.4 | 7.7 | 48.1 | 0.26 | -71.3 | 1.672300 |
| Bajaj Finance | 13.0 | 9.4 | 28.6 | 0.21 | -32.7 | 1.297916 |
| **Nifty 50** | 9.1 | 8.5 | 13.9 | 0.16 | -16.5 | 1.00 |
| Nestle India | 9.1 | 7.4 | 20.0 | 0.11 | -24.2 | 0.533198|
| TCS | -1.2 | -3.8 | 23.2 | -0.35 | -53.4 | 0.816773  |
| Asian Paints | -0.8 | -3.2 | 22.0 | -0.35 | -39.0 |  0.744620 |

### Charts

![Cumulative returns](images/cumulative_returns.png)
![Maximum drawdown](images/max_drawdown.png)
![Correlation heatmap](images/correlation_heatmap.png)
![Risk-return scatter](images/risk_return_scatter.png)
![Return distributions](images/returns_histogram.png)
![Rolling volatility](images/rolling_volatility.png)

## Key findings

1. **Higher returns came with higher risk, but not in proportion.** Eternal had the highest return (32.6%) and the best Sharpe ratio (0.56), but also a maximum drawdown of -70.8%. Power Grid had the second-best Sharpe ratio (0.51) with roughly half of Eternal's volatility (25.0% against 45.5%).
2. **The Nifty was the least risky series.** It had the lowest volatility (13.9%) and the smallest drawdown (-16.5%). Five of the eight stocks beat it on Sharpe ratio, and three (Nestle, TCS, Asian Paints) did not.
3. **TCS and Asian Paints lost money over the period,** with CAGRs of -3.8% and -3.2% and drawdowns of -53.4% and -39.0%.
4. **Volatility drag is large for volatile stocks.** Adani Enterprises had an arithmetic return of 19.4% but a CAGR of only 7.7%. Eternal fell from 32.6% to 25.0%. The arithmetic mean overstates the growth an investor actually earned.
5. **Risk changes over time.** Adani Enterprises' 60-day volatility peaked at about [131.2]% on 10 April 2023, while the Nifty's volatility was only about [11.4]% and the other stocks were calm, so this episode looks **stock-specific**, not market-wide. Eternal's volatility fell from roughly 70% in early 2022 to about 35-40% by late 2023 (read from the chart).
6. **Diversification:** [Eternal and Cipla are the best Diversification Stock due to least Correlation].
7. **Beta:** [Highest Beta Stock is ADANIENT and lowest Beta stock is CIPLA, Adani Enterprises had the highest beta because it is a cyclical, debt-funded, sentiment-driven business that amplifies market moves, while Cipla had the lowest because pharma is a defensive sector with steady demand and drivers largely independent of the domestic market].
8. **Fat tails:** The histograms show a taller, narrower peak than the normal curve and extreme days far outside it. Excess kurtosis was 3.65 for the Nifty and 5.95 for Eternal (a normal distribution gives 0). 1.30% of Nifty days and 1.54% of Eternal days were more than 3 standard deviations from the mean, against about 0.27% for a normal distribution. The Nifty's worst day (-5.9% on 4 June 2024) was 6.8 standard deviations below its average, and Eternal's (-19.6% on 24 January 2022) was 6.9 standard deviations below, which a normal distribution would treat as virtually impossible. This means volatility (standard deviation) understates the risk of extreme moves, and the Sharpe ratio and the Markowitz optimiser, which rely only on mean and variance, do not capture this tail risk.

## Limitations

- **Past performance only.** Everything here describes 2021-2026 and does not predict the future.
- **Single time window.** Maximum drawdown and Sharpe ratios depend heavily on the dates chosen, and a different five-year window could rank the stocks differently.
- **Arithmetic mean overstates compound growth** for volatile stocks (see CAGR and the volatility drag in finding 4).
- **Volatility treats up and down moves equally** and assumes returns are roughly normal, which understates the frequency of extreme days (fat tails).
- **Constant risk-free rate.** An average yield is used for the whole period, although yields moved over time.
- **Small, hand-picked basket.** Eight stocks that exist today, which can flatter results (survivorship) and is not a representative sample of the market.
- **Short history for Eternal,** which only listed in July 2021, so its early volatility reflects a newly listed stock.

## Repository structure

```
.
├── README.md
├── notebook.ipynb          # analysis notebook
├── data/
│   ├── Nestle_Ind.csv, AsianPaints.csv, Cipla.csv, Eternal.csv,
│   │   PowerGrid.csv, TCS.csv, BajajFin.csv, Adani.csv, Nifty.csv
│   └── INDIRLTLT01STM.csv  # FRED risk-free rate series
└── images/                 # saved charts used in this README
```

## How to run

```
pip install numpy pandas matplotlib yfinance jupyter
jupyter notebook
```

Open the notebook and choose Run All. Price data is read from the CSV files in `data/`, so the results can be reproduced without downloading again.

## Next: Project 8, Markowitz portfolio optimiser

Uses the annualised returns and the annualised covariance matrix from this analysis to simulate thousands of portfolios, plot the efficient frontier, find the minimum-variance and maximum-Sharpe portfolios, and test how they perform out of sample.

## Tools

Python, NumPy, Pandas, Matplotlib, Jupyter, yfinance