# Risk Analysis and Portfolio Optimiser

Analyzing the risk and return of a basket of large-cap Indian stocks and building a
Markowitz portfolio optimizer, using Python (NumPy, Pandas, Matplotlib).

## Status
Work in progress. Day 1: data collection and returns.

## Stocks selected
| Stock | Sector | Why chosen |
|---|---|---|
| Nestle India | FMCG | Defensive consumer staples business with stable demand |
| Asian Paints | Consumer Durables | Market leader in paints, linked to housing and consumption |
| Cipla Ltd. | Pharmaceuticals | Healthcare exposure, less tied to the economic cycle |
| Eternal Ltd. | Consumer Services | High-growth, new-age consumer internet business |
| Power Grid Corporation of India Ltd. | Power | Regulated, utility-like returns with steady cash flows |
| Tata Consultancy Services Ltd. | Information Technology | Large IT exporter, earnings driven by global demand and the rupee |
| Bajaj Finance Ltd. | Financial Services (NBFC) | Lending business, sensitive to interest rates and credit cycles |
| Adani Enterprises Ltd. | Metals and Mining | Cyclical, high-volatility conglomerate for contrast |

Benchmark: Nifty 50 index

The stocks come from eight different sectors, so the basket should show a range of
risk levels and correlations.

## Data
- Source: [Yahoo Finance]
- Period: [13 December 2021] to [11 December 2026]
- Frequency: daily adjusted close prices

## Planned work
1. Returns, volatility, Sharpe ratio, drawdown, beta
2. Correlation analysis
3. Efficient frontier and optimal portfolios
4. Out-of-sample test

## Tools
Python, NumPy, Pandas, Matplotlib, Jupyter