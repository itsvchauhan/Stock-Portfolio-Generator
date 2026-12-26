<p align="center">
  <img src="docs/animations/two-portfolios.svg" alt="The growth portfolio returned 149.4% against 86.5% for the S&P 500. The low-risk portfolio had daily swings of 0.65% against 0.99%." width="100%">
</p>

**A robo-advisor that builds two investment portfolios from one list of stocks.** Portfolio A aims for the highest growth. Portfolio B aims for the lowest risk. The code reads the list, scores every stock, picks 10 to 20 of them and decides how much of each to buy.

Built by Vansh Chauhan, Brian Zhang and Jenny Liu.

## Results at a glance

Over October 2, 2023 to September 30, 2026, using daily closing prices in Canadian dollars:

| | Three-year return | Daily standard deviation |
| --- | --- | --- |
| **Portfolio A: Growth, $1,000,000** | **149.4%** | 1.27% |
| Same stocks, equal weights | 145.5% | 1.12% |
| **Portfolio B: Low risk, $750,000** | 72.8% | **0.65%** |
| Same stocks, equal weights | 59.6% | 0.74% |
| S&P 500 | 86.5% | 0.99% |

Over the three years Portfolio A returned **35.6% a year**, with a **Sharpe ratio of 1.48** (return above the risk-free rate for each unit of risk). The S&P 500 returned 23.1% a year, with a Sharpe ratio of 1.22.

*Daily standard deviation is how much a portfolio's value typically moves in a day. Lower is calmer. These are results on past prices, and historical results don't guarantee future performance.*

**The rules for both portfolios:** 10 to 20 stocks, at most 15% in any stock and at most 40% in any sector, with currency conversion and purchase fees paid from the portfolio's budget.

**Jump to:** [Portfolio A: Growth](#portfolio-a-growth) · [Portfolio B: Low risk](#portfolio-b-low-risk) · [What I worked on](#what-i-worked-on) · [Sources](#sources)

*The animations use example numbers to explain each idea, except the growth score weights, which are the real ones.*

---

## Portfolio A: Growth

Aims for the highest return. Future returns can't be predicted from past prices alone, so every stock gets a growth score built from six signals.

<img src="docs/animations/growth-score.svg" alt="How each signal counts towards the growth score: momentum plus 1, revenue growth plus 0.875, uneven revenue minus 0.25, dividends minus 0.375, a negative Sharpe ratio minus 0.4 and each sudden drop minus 1.5" width="100%">

| Signal | What it measures | Why it counts |
| --- | --- | --- |
| Momentum (+1) | Price change over a year, ending one month before the data does | Strong trends tend to continue, but the latest month often reverses (Nasdaq, 2024; Investopedia, 2021) |
| Revenue growth (+0.875) | Compound annual growth rate over three years (Martin, 2025) | Shows the business itself growing, without the distortion of a simple average (Brock, 2025) |
| Uneven revenue (−0.25) | Standard deviation of yearly revenue growth | Steady growth is more likely to last. Low weight, since it rests on only three data points |
| Dividends (−0.375) | Recent dividend yield, with a one-year half life (a payment from a year ago counts half) | Cash paid out isn't reinvested in growth. Low weight, since banks pay them by habit |
| Sharpe ratio (+0.4) | Recent return above T-bills (CBIL.TO) per unit of risk. Only negative values count | Penalizes stocks whose returns weren't worth the risk |
| Sudden drops (−1.5 each) | Falls of 20% or more within 15 trading days | Our own warning sign for company-specific risk |

The signals are in different units, so each one is turned into a z-score (how far a stock sits from the average) before weighting (Nevil, 2025). A stock missing data gets the worst score for that signal.

<img src="docs/animations/drops.svg" alt="Example: a price line is split into 15 day periods. One period falls 26 percent, so the stock loses 1.5 points" width="100%">

**Every stock's growth score.** The ten in green made it into Portfolio A.

<img src="docs/screenshots/growth-scores.png" alt="Bar chart of growth scores for every stock, with the ten in Portfolio A in green, led by LLY, SHOP.TO and CAT" width="100%">

### Choosing how much to buy

<img src="docs/animations/weighting.svg" alt="Example: eleven stocks are weighted by score. The top one is capped at 15 percent, the extra is shared by the others, and the eleventh gets nothing, leaving ten" width="100%">

1. Take the 11 highest scores, at most 3 per sector.
2. Shift the scores so the 11th is zero. It gets no money, and each of the other 10 is weighted by how far it beats it.
3. Cap each stock at 15% and each sector at 40%, and share the extra among the rest.

We hold 10, the fewest the rules allow, because every extra stock would have a lower score.

### Did it work?

<img src="docs/screenshots/portfolio-a-holdings.png" alt="Portfolio A holdings: ten stocks with price, shares, value and weight" width="100%">

<img src="docs/screenshots/rule-checks.png" alt="All six rule checks pass and the total cost is exactly 1,000,000 dollars" width="55%">

<img src="docs/screenshots/portfolio-a-vs-equal.png" alt="Optimized weights against equal weights for Portfolio A" width="100%">

Our weights returned 149.4% over three years, 3.8 points more than equal weights and well above the S&P 500's 86.5%. The price was bigger daily swings (1.27% against 1.12% for equal weights and 0.99% for the S&P 500). That's an accepted tradeoff, since this portfolio aims for return.

**Limits**

- **Tested on the data it was built from.** Stocks were scored on the same three years the return is measured over, so expect less on new data.
- **Concentrated.** A few stocks and sectors carry much of the money, and nothing here reduces market-wide risk.
- **No size filter.** A small company with high momentum could be picked.
- **Momentum can reverse sharply,** and a buy-and-hold portfolio would ride the whole fall.

---

## Portfolio B: Low risk

Aims for the **lowest standard deviation of daily returns**, in Canadian dollars.

### Ranking stocks by risk

Each stock gets a risk score, where lower is safer:

```text
Risk score = 0.3 × (standard deviation z-score)
           + 0.7 × (beta z-score)
           + 10  × (number of drops)
           + 10  × (1 if market cap < $20B CAD)
```

- **Beta** (how much a stock moves with the S&P 500) is weighted more, because market risk is the part diversification can't remove.
- **Drops** are falls of 20% or more within 5 trading days, a tighter window than Portfolio A's to catch only the sharpest ones.
- **Large penalties** push crashed and small companies to the bottom, while keeping them as a last resort if the rules need more stocks.

<img src="docs/screenshots/risk-scores.png" alt="Bar chart of risk scores for every stock, safest first, with the twelve in Portfolio B in green, led by T.TO, KO and MO" width="100%">

The twelve in green made it into Portfolio B. PM and BMY scored well, but their sectors already had four stocks. Bars cut off at 2 show their real scores on top.

### Picking the stocks

<img src="docs/animations/picker.svg" alt="Example: the safest stock swings 0.90 percent a day alone. Adding Stock A gives 0.86, Stock B 0.71 and Stock C 0.94, so Stock B is added and the search repeats" width="100%">

Start with the safest stock, then keep adding whichever one makes the whole portfolio calmest, with at most 4 per sector. Only stocks scoring below −0.5 are considered at first, so risky stocks don't get in just because they offset calm ones. The cutoff loosens only if fewer than 10 qualify.

This works because stocks that move differently partly cancel each other out:

<img src="docs/animations/mixing.svg" alt="Example: two jumpy stocks that move in opposite directions make a much calmer line when half the money is in each" width="100%">

### Optimizing the weights

<img src="docs/animations/optimizer.svg" alt="A one year window steps through three years of prices, 24 times. Each time the weights are adjusted to lower the swings, then all 24 results are averaged" width="100%">

Starting from equal weights, the optimizer moves 1% from one stock to another whenever that lowers volatility. It does this on 24 overlapping one-year windows and averages the results, so no single year decides the weights. Each stock stays between 2% and 15%, each sector under 40%, and moves that drop expected return below inflation are rejected.

The 1% step is an arbitrary choice. A smaller one, such as 0.01%, would be finer but slower.

### Did it work?

<img src="docs/screenshots/portfolio-b-holdings.png" alt="Portfolio B holdings: twelve stocks with price, shares, value and weight" width="100%">

<img src="docs/screenshots/portfolio-b-vs-equal.png" alt="Optimized weights against equal weights for Portfolio B" width="100%">

The optimized weights cut daily swings from 0.74% to 0.65%, about 11% calmer than equal weights, and returned 72.8% against 59.6%. We wouldn't expect to get both every time.

<img src="docs/screenshots/correlations.png" alt="Correlation matrix of the twelve low-risk stocks" width="100%">

No pair is negatively correlated, but several barely move together (T.TO and LMT: 0.012), which is where the calm comes from.

**Limits**

- **In-sample.** The inflation check uses returns from all three years, and results are measured on those same years.
- **One market period.** The data has no crash like 2008.
- **Concentrated.** T.TO, RY.TO and TD.TO are about 43% of the portfolio and share Canadian economic risk, and four healthcare stocks could fall together.
- **Currency.** A stronger Canadian dollar would shrink the value of the US holdings.
- **Simplified picker.** It compares candidates at equal weights, so it can miss a stock that would help more at a different weight.

<sub>Tables and charts come from running <code>main.ipynb</code>. Prices are from 2023-10-02 to 2026-09-30, and Yahoo Finance revises past prices, so reruns can differ slightly.</sub>

---

## What I worked on

- **Growth portfolio:** built the strategy that returned 35.6% a year over the three-year backtest, with a Sharpe ratio of 1.48 against 1.22 for the S&P 500
- **Low-risk portfolio:** reached 0.65% daily volatility, 34% below the S&P 500
- **Statistics and scoring:** designed a 6-factor growth score, including momentum, Sharpe ratio and revenue growth, and a 4-factor risk score using beta, volatility, crash frequency and market cap
- **Algorithms:** wrote the Python code that picks eligible stocks, weights them and works out fees within each portfolio's budget

## Built with

Python, pandas, NumPy and Jupyter, with prices and financial statements from Yahoo Finance (`yfinance`).

Everything is in [`main.ipynb`](main.ipynb), which reads the list of stocks from [`Tickers.csv`](Tickers.csv).

## Sources

- Brock, C. (2025, April 9). *What is the compound annual growth rate?* The Motley Fool. https://www.fool.com/terms/c/compound-annual-growth-rate/
- Investopedia. (2021, March 4). *Momentum indicates stock price strength.* https://www.investopedia.com/articles/technical/081501.asp
- Martin, V. (2025, February 11). *Compound annual growth rate (CAGR) definition.* Investing.com. https://www.investing.com/academy/analysis/compound-annual-growth-rate-formula/
- Nasdaq. (2024). *Stock investing using momentum.* https://www.nasdaq.com/articles/stock-investing-using-momentum
- Nevil, S. (2025, March 11). *What a Z-score tells us.* Investopedia. https://www.investopedia.com/terms/z/zscore.asp
