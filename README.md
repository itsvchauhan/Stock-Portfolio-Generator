<p align="center">
  <img src="docs/banner.svg" alt="The growth portfolio returned 149.7% against 86.5% for the S&P 500. The low-risk portfolio had daily swings of 0.65% against 0.99%." width="100%">
</p>

A robo-advisor in one Python notebook. Give it a list of tickers and it picks the stocks, sets the weights and buys two portfolios for two very different clients.

| | Client A: growth | Client B: low risk |
| --- | --- | --- |
| **Budget** | $1,000,000 CAD | $750,000 CAD |
| **Goal** | Highest expected return | Smallest daily swings |
| **Picks stocks by** | Growth score from six metrics, led by momentum | Volatility, beta, past crashes and company size |
| **3-year return** | **149.7%** | 72.8% |
| **Daily volatility** | 1.27% | **0.65%** |

Over the same period, the S&P 500 returned 86.5% with 0.99% daily volatility.

> [!NOTE]
> These are backtest results from October 2, 2023 to September 30, 2026. The same period was used to choose the stocks, so they don't predict future returns.

## How it works

```mermaid
flowchart LR
  T[Tickers.csv] --> C[Drop ineligible<br/>tickers]
  C --> A[Score for growth] --> WA[Weight toward<br/>top scores] --> PA[Portfolio A]
  C --> B[Rank by risk] --> WB[Average the best weights<br/>from 24 one-year windows] --> PB[Portfolio B]
```

Both portfolios hold 10 to 20 stocks, with at most 15% in one stock and 40% in one sector. Fees and US dollar conversion are included.

## What we learned

- Growth beat equal weighting by 4.2 percentage points, but equal weighting did better per unit of risk.
- For the low-risk client, our weights cut daily volatility from 0.74% to 0.65%.
- Three Canadian stocks make up about 43% of the low-risk portfolio, so a Canadian downturn would hurt it.

## Open it

The finished work is in [Team_11_Assignment_2026.ipynb](Team_11_Assignment_2026.ipynb). The other notebooks are earlier drafts.

## Team

Brian Zhang, Vansh Chauhan and Jenny Liu, for CFM 101 at the University of Waterloo
