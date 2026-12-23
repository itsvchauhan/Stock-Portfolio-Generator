<p align="center">
  <img src="docs/banner.svg" alt="The growth portfolio returned 149.7% against 86.5% for the S&P 500. The low-risk portfolio had daily swings of 0.65% against 0.99%." width="100%">
</p>

**Give this project a list of stocks and it builds a full investment portfolio.** It picks the stocks, decides how much of each to buy, and does it for two clients who want opposite things: one wants growth, the other wants safety.

Built by a team of three for CFM 101 at the University of Waterloo, November 2026. This is my fork of the [original repo](https://github.com/Moonlqht/Stock-Portfolio-Generator).

## Results

| | Growth client | Low-risk client | S&P 500 |
| --- | --- | --- | --- |
| **Money to invest** | $1,000,000 | $750,000 | |
| **Three-year return** | **149.7%** | 72.8% | 86.5% |
| **Typical daily swing** | 1.27% | **0.65%** | 0.99% |

The growth portfolio beat the market, and the low-risk portfolio moved about a third less from day to day.

> [!NOTE]
> This is a test on past prices, from October 2023 to September 2026. The same period was used to choose the stocks, so it doesn't predict future returns.

## How it works

<img src="docs/picking.svg" alt="The project starts with about 40 stocks, drops any that break the rules, scores the rest, then keeps the best and decides how much of each to buy." width="100%">

*An illustration of the steps, not the real picks.*

- **For growth,** each stock gets a score from six measures. Recent price growth counts the most, and sudden crashes count heavily against it.
- **For low risk,** it starts with the safest stock and keeps adding whichever one makes the whole portfolio calmest.
- **Rules for both:** 10 to 20 stocks, no more than 15% in one stock and no more than 40% in one industry. Fees and US dollar conversion are included.

## Why mixing stocks lowers risk

When one stock falls while another rises, the swings partly cancel out. The low-risk portfolio is built around this idea.

<img src="docs/diversify.svg" alt="Example: two stocks that swing in opposite directions make a much calmer line when held together." width="100%">

## What I worked on

- Converting US prices to Canadian dollars
- Checking that every portfolio follows the rules, and exporting the final version
- Building and explaining the low-risk portfolio, together with my teammates
- Comparing our results with splitting the money equally

## What we learned

- For growth, our mix beat an equal split by 4.2 percentage points, but it was riskier.
- For low risk, our mix cut daily swings from 0.74% to 0.65%.
- Three Canadian stocks make up about 43% of the low-risk portfolio, so a downturn in Canada would hurt it.

## Built with

Python, pandas, NumPy and Jupyter, with prices from Yahoo Finance.

The finished work is in [Team_11_Assignment_2026.ipynb](Team_11_Assignment_2026.ipynb). The other notebooks are earlier drafts.

## Team

Brian Zhang, Vansh Chauhan and Jenny Liu
