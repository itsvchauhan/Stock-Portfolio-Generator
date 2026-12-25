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

Portfolio A aims for the highest expected return. Since future returns can't be predicted accurately by optimizing on past data, our strategy scores every stock on current/historical signs of continued future growth, using more fundamentals and forward looking metrics to pick the highest scoring stocks, and gives more weight to the higher growth potential stocks.

### Stage 1: Collect the data

The period chosen for our historical sampling/data was 2023-10-02 to 2026-09-30. We chose this because this is a long-term growth strategy. This spans 3 years, and so gives a longer-term picture for statistics we will be using. Also, going further back, we noticed that some stocks were missing data we needed, some may not exist, and their businesses may not be similar to what they are today. 3 years is a good middle ground for how much data we can consider, and it's the same justification for the low risk portfolio using the same sampling period.

Notably, we download a treasury bill ETF (CBIL.TO), which stands in for the risk-free rate that we compare every stock against.

### Stage 2: Score every stock

We calculate 6 metrics, each rewarding or penalizing a stock's overall growth score.

<img src="docs/animations/growth-score.svg" alt="How each signal counts towards the growth score: momentum plus 1, revenue growth plus 0.875, uneven revenue minus 0.25, dividends minus 0.375, a negative Sharpe ratio minus 0.4 and each sudden drop minus 1.5" width="100%">

The first metric is one we created ourselves: how often a stock suddenly falls.

<img src="docs/animations/drops.svg" alt="Example: a price line is split into 15 day periods. One period falls 26 percent, so the stock loses 1.5 points" width="100%">

**Open any metric for how it works and why we chose it:**

<details>
<summary><b>1. Number of drops</b></summary>
<br>

We created this statistic as a rough warning sign of sudden losses. While std already looks at volatility, we specifically want to capture company risks that decrease value quickly. If a stock loses 20% within a few weeks due to company-specific news or shocks, such as earnings reports, similar events could happen again in the future. This accounts for non-market / business risk.

We split our sample into 15 trading day periods (about 3 trading weeks) and count how many times the stock fell by 20% or more within one of those periods. Stocks that dropped suddenly more often in the past have faced more company-specific news or shocks, such as earnings reports or regulation.

If the market as a whole declines sharply within 3 weeks in our sample, many stocks are penalized at once, so no single stock is shown as having a better growth score. However, if a specific stock or industry declines sharply while others don't, our penalty helps differentiate which stocks to pick. This directly captures non-market risks like poor management decisions or shocks from news, which can characterize certain stocks and industries since they occur more frequently for them than for others.

Each drop decreases the score by 1.5 units, because when we invest in stocks we want consistent growth. A stock with a history of plummeting in price can't be expected to have a stable long-term growth pattern, which is why we weigh each drop so harshly.

</details>

<details>
<summary><b>2. Price momentum</b></summary>
<br>

Momentum measures how much a stock's price has risen over the past year. It's our most heavily weighted metric since it's a well used trading strategy for growth, and it's a useful indicator of the strength of a stock's price trend (Investopedia, 2021), and we want stocks that would continue in a strong upward trend. By Investopedia it's calculated as:

> Latest Price - Historical Price

However, this formula measures the change in dollars, which can't be compared across stocks with very different prices (eg. Berkshire Hathaway would be an outlier). The same dollar change means something completely different depending on the stock's price magnitude. So, we adjusted the raw dollar differences into a percentage return, to turn it into a comparative statistic (i.e. just rate of return):

> Momentum = (Latest Price − Historical Price) / Historical Price = (Latest Price / Historical Price) − 1

Our momentum calculation window ends one month before our price data does, which is a widely accepted standard in momentum strategies (Nasdaq, 2024). Over very short periods, stock prices tend to partially reverse. That is, a stock that rose sharply over the past month is slightly more likely to fall back the following month. Including that month would add noise that works against the longer-term trend we're trying to capture.

</details>

<details>
<summary><b>3. Dividends paid</b></summary>
<br>

We find each dividend payment a stock makes during our sample period and divide it by the stock's price on the ex-dividend date to calculate what we call "dividend yield." Each of these yields is then weighted by how recent it is using a half life of 1 trading year (a payment from a year ago counts half as much as one today). We then sum up these weighted yields over the sample period for each stock.

**Why we penalize dividends:** Paying dividends is a signal for slower growth / maturity: companies can optionally pay dividends. Companies that have investments / growth opportunities to seize (have better ways to use the cash productively) reinvest into the business rather than paying dividends. A company paying dividends does so when it often has nothing better to do with the cash (than to appease investors). Thus, a company paying dividends is less likely to reinvest in the business for future growth, and is expected to increase less in share price in the future, as they are not actively trying to grow the value of the company as much as other companies.

**Why half life:** A company that paid dividends 3 years ago may not be doing so anymore today and should be penalized less than other companies that still do so today. If they were not trying to grow before but are trying to grow now, they should be penalized less (i.e. dividends from longer ago should be considered / weighted less, thus use half life).

However, this can't be used as a perfect indicator that a company is growing. For example, most tech firms aren't expected to pay out dividends, while most banks consistently pay out dividends. This is why we used it, but with a lower weight.

</details>

<details>
<summary><b>4. Sharpe ratio</b></summary>
<br>

It's commonly used to measure risk-adjusted returns, and to see if a stock can outperform a risk free investment in government bonds. The momentum/return alone doesn't tell us how much risk the company took on to earn that return, which Sharpe tells us (if we took on a fair amount of risk to earn that return). We calculated it as:

> (Return - risk free rate) / standard deviation

For each stock, we take its daily returns over our sample and find the average return, and standard deviation, giving recent days more weight using a half life of 1 trading year, so the result better reflects how the stock behaves today. We calculate the same average return for a treasury bill ETF (CBIL.TO), which is our risk-free rate.

After calculating Sharpe, we only consider it if it's negative (if it's positive it gets set to 0). A negative Sharpe means the stock didn't even beat risk-free bonds, so these stocks are penalized in proportion to how far below 0 they are (so a stock near 0 Sharpe isn't penalized as hard as a really poor Sharpe stock). 

We don't reward stocks that pass, since a high Sharpe ratio can come from low volatility, not just high returns. This is already accounted for in our momentum and revenue metrics, so Sharpe is only used to filter out stocks whose returns weren't worth their risk in the first place.

</details>

<details>
<summary><b>5. Revenue growth (CAGR)</b></summary>
<br>

This measures how fast a company's yearly revenue (not price) grows on average each year. We use yfinance to pull financial statements from the past 3 years for this.

> CAGR = (latest yearly revenue / oldest yearly revenue) ^ (1 / number of years) - 1

This is the standard compound annual growth rate formula (Martin, 2025).

We use CAGR instead of a simple average since average annual return tends to overstate actual growth and CAGR is a more realistic and conservative figure (Brock, 2025). This happens because each year's percentage change is measured from a different starting amount for that year. CAGR only uses the start and end values of revenue, giving a steady yearly growth rate.

We used this to measure revenue since that shows the growth of the fundamental business itself unrelated to investor/market sentiment or speculation. If revenue isn't growing, then there isn't much room for profit of the business to grow either, which influences stock price. Also, revenue is important for considering early stage companies that may have growing revenues, but are still dealing with early-stage expenses that may subside in the future, leading to a rapid-growth stock.

</details>

<details>
<summary><b>6. Revenue growth consistency</b></summary>
<br>

We measure how consistently a company's revenue grows year over year. While revenue CAGR measures how much it grew overall, it doesn't show the in-between risk or volatility in that growth. We calculate revenue growth std as follows:

We take the percentage change in revenue each year (i.e. the yearly growth rate), then take the standard deviation of those yearly growth rates. We consider 3 yearly growth rates, since requiring more data would leave too many stocks with missing values.

A low value means the company's revenue grows at a steady, predictable rate each year, which is more likely to continue. A high value means growth was more volatile, e.g. driven by a short burst of growth from one-off events that may not repeat in the future. It favours companies whose revenue is not just stable, but increasing year after year at a steady pace.

This metric gets a lower weight since it's based on only 3 yearly growth rates, which isn't a very large sample.

</details>

<details>
<summary><b>How we compare metrics with different units (z-scores)</b></summary>
<br>

Since a lot of the values we're getting are in different units and scales, the values from one metric can be completely different from the values of another metric. To fix this, we convert each metric into a z-score.

> z-score = (stock's metric value - avg. value across all stocks) / standard deviation of metric across all stocks

The z-score gives a standardized measurement of how far the metric for a stock is from the mean, in terms of standard deviations, putting every metric onto the same comparable scale centered at z = 0. 

If a stock is missing data or a metric, it gets the worst z-score for that metric out of all other stocks (we assume the worst case, and work with what best stocks we can find from the rest). The exception is drops; we just give a penalty of 1.5 points per drop for that stock.

</details>

**The final formula:**

```text
Growth score = -1.5   × (number of drops)
             + 1      × (momentum z-score)
             - 0.375  × (dividend yield z-score)
             + 0.4    × (Sharpe check z-score)
             + 0.875  × (revenue CAGR z-score)
             - 0.25   × (revenue growth std z-score)
```

**Every stock's growth score** from the notebook. The ten in green made it into Portfolio A.

<img src="docs/screenshots/growth-scores.png" alt="Bar chart of growth scores for every stock, with the ten in Portfolio A in green, led by LLY, SHOP.TO and CAT" width="100%">

### Stage 3: Decide how much of each to buy

<img src="docs/animations/weighting.svg" alt="Example: eleven stocks are weighted by score. The top one is capped at 15 percent, the extra is shared by the others, and the eleventh gets nothing, leaving ten" width="100%">

We take the highest scores, at most 3 per sector, and give higher scores more money, up to 15% in one stock and 40% in one sector.

<details>
<summary><b>How stocks are picked and weighted</b></summary>
<br>

We rank every stock from highest to lowest growth score, go down the list, and pick stocks in order. We take at most 3 from each sector to diversify against the business risk of any single industry: if one industry has bad news, at most 3 of our stocks are affected so overall there should still be some growth / positive returns. We keep picking until we have 11 stocks. We then take the growth scores of these 11 stocks and shift them down until the 11th (lowest-ranked) stock reaches a score of 0, then run our weighting algorithm.

It assigns each stock a weight in proportion to its new shifted score, so a stock that scored higher gets more weight (due to its higher long-term growth potential). We assign weights starting from the highest-scoring stocks first, making sure no stock gets more than 15% and no sector goes above 40%. If a stock would go over either limit, we cap it (at 15%, or at whatever weightage is left in its sector), and the leftover weight is shared among the remaining stocks in proportion to their scores. In the end, we drop the 11th stock since it ends up with a weight of 0%, leaving our final 10 stocks. 

Why start with 11: if the 10th stock were the zero point, it would get no money and we would hold only 9. Using the first stock left out as zero gives all 10 some weight, in proportion to how far they beat it.

We wanted to end up with 10 stocks since that is the minimum in our rules, and our stocks are picked in order of growth score. Every additional stock would have a lower score and dilutes the portfolio's expected return. It would decrease risk, but also decrease returns, which we don't want.

</details>

### Did it work?

**What it bought.** The final Portfolio A, then the notebook checking it against every rule:

<img src="docs/screenshots/portfolio-a-holdings.png" alt="Portfolio A holdings: ten stocks with price, shares, value and weight" width="100%">

<img src="docs/screenshots/rule-checks.png" alt="All six rule checks pass and the total cost is exactly 1,000,000 dollars" width="55%">

<img src="docs/screenshots/portfolio-a-vs-equal.png" alt="Optimized weights against equal weights for Portfolio A" width="100%">

<sub>Output from running <code>main.ipynb</code> on December 25, 2026. Yahoo Finance revises past prices, so figures can differ slightly from the tables above.</sub>

Our weighting returned 3.8 percentage points more than equal weighting over three years. Our portfolio returned 149.4% over the three years. The tradeoff was that our daily standard deviation was higher (1.27% vs 1.12%). This makes sense since the weighted portfolio puts more money into faster growing but more volatile stocks, concentrated in fewer stocks too. Per unit of risk, equal weighting does better, but Portfolio A aims for the highest expected return, not risk-adjusted return, so we accept this.

We also outperformed the S&P 500 / market during this period, which had returns of 86.54%, but a much lower standard deviation of 0.9941%. It's the same tradeoff as above, more risk for higher returns.

Importantly, we did not optimize our weights or stock picks to maximize returns alone over this period. These were chosen using financial fundamentals and signals for growth. This reduces the risk that our results are overfitted to this period, and makes it more likely that the portfolio performs similarly in other periods. However, since our momentum and Sharpe are based on this period, it's not guaranteed that the same results would occur in the future (i.e. historical results don't guarantee future performance).

### What could go wrong

<details>
<summary><b>Risks: testing on past data, diversification, company size and momentum</b></summary>
<br>

- **Tested on the data it was built from:** we scored the stocks using the same three years we measure returns over, so the backtest is likely better than what the strategy would do on new data.

- **Limited diversification:** Although our sector cap limits each sector to 3 stocks, stocks within the same sector tend to be closely correlated, since they're affected by the same industry news and regulation. A single sector can still make up to 40% of the portfolio, so a shock in a sector could reduce returns on much of the portfolio. On top of this, our weighting concentrates investment into the top stocks which further risks the strategy if any of those face poor performance or business problems in the future. Even worse would be a marketwide downturn, since we didn't focus on reducing market risk.

- **Raw company size missing:** One factor that our portfolio doesn't consider is the raw company size through market cap. This means that a penny stock with high momentum could be chosen, but there was no differentiation from a company with magnitudes higher revenue. Thus, if the portfolio ends up carrying too many penny stocks / startups, these funds are a lot more risky, and are much more likely to fail in the future, which could ruin portfolio growth. But from our stock samples and testing, it doesn't seem like a large problem.

- **Momentum can reverse sharply:** We weight momentum the highest, but if the market sentiment shifts on large momentum stocks, historical high return stocks can turn into declining stocks in the future. Since Portfolio A is buy and hold, it would be exposed to the full decline.

</details>

---

## Portfolio B: Low risk

Portfolio B aims for the **lowest risk**, defined as the standard deviation of daily portfolio returns in CAD.

### Stage 1: Collect the market data

We compare every stock with the S&P 500 over the same three years.

<details>
<summary><b>How we use the S&P 500</b></summary>
<br>

We download data of the S&P 500 over the same period as our stock data. The closing prices of the index represent the market and are used to calculate beta.

We use the same 2023-10-02 to 2026-09-30 window as Portfolio A, for the same reasons. It is also a long enough stretch for a long-term, low-risk portfolio.

We chose the S&P 500 since it is a very broad/diversified, market-cap-weighted index. It also represents the Canada and US markets overall pretty well (where all the stocks are coming from): while all S&P 500 stocks are US-based, the US market makes up the majority of the equity value in these two countries, so it is a reasonable choice, the same justification as for Portfolio A.

</details>

### Stage 2: Measure every stock

For every stock we calculate 4 statistics. **Open any one for how it works and why we chose it:**

<details>
<summary><b>1. Standard deviation of daily returns</b></summary>
<br>

This is how Portfolio B defines risk, so we start with this calculation. It is by definition a measure of the stock's volatility in its returns, where we used daily returns to increase the number of data points we have over a smaller historical period (since going too far back means businesses may not be similar to what they are today, making statistics misleading).

</details>

<details>
<summary><b>2. Beta</b></summary>
<br>

Beta is calculated as the covariance of the stock's returns with the market divided by the market's variance. We use daily returns, with the S&P 500 converted to CAD so it matches our stock prices.

While we can diversify our stocks to remove industry or business risk, this still would not remove market risk since all the stocks chosen are subject to shocks/volatility of the underlying market. So, to minimize the impacts of market risk, we focus on picking stocks with low beta (i.e. when the market moves in a direction, these stocks move less in that direction, compared to others). This is important because the portfolio is buy and hold, so in a market downturn it does not exit its positions, and we need our stocks to minimize losses to maintain stability in this potential situation.

</details>

<details>
<summary><b>3. Number of drops</b></summary>
<br>

We created this statistic as a rough warning sign of sudden losses. While std already looks at volatility, we specifically want to capture company risks that decrease value quickly. If a stock loses 20% within a week due to company-specific news or shocks, such as earnings reports, similar events could happen again in the future. This accounts for non-market / business risk.

This is the same idea as in Portfolio A, with a tighter window on purpose: a week instead of three, to catch only the sharpest falls. We split our sample into 5 trading day periods (about 1 trading week) and count how many times the stock fell by 20% or more within one of those periods. Stocks that dropped suddenly more often in the past have faced more company-specific news or shocks, such as earnings reports or regulation.

If the market as a whole declines sharply within 1 week in our sample, many stocks are penalized at once, so it doesn't change the rankings much. However, if a specific stock or industry declines sharply while others don't, our penalty helps differentiate which stocks to pick. This directly captures non-market risks like poor management decisions or shocks from news, which can characterize certain stocks and industries since they occur more frequently for them than for others.

</details>

<details>
<summary><b>4. Market cap</b></summary>
<br>

Large and mature companies often have steady revenue streams, earnings, and are usually more stable than penny stocks. Specifically, we don't want to invest in a penny stock, startup, or similar company, that is simply stagnant or has low volume. On paper, these stocks may have low volatility, but their price could change dramatically in the future, often because these firms are more likely to go bankrupt / fail as businesses. So, instead we focus on established businesses that are less likely to face such events.

</details>

### Stage 3: Rank by risk

Each stock is given a risk score, where lower is safer. Stocks are sorted from safest to riskiest.

```text
Risk score = 0.3 × (std z-score)
           + 0.7 × (beta z-score)
           + 10  × (number of drops)
           + 10  × (1 if market cap < $20B CAD)
```

<details>
<summary><b>Why these weights and penalties</b></summary>
<br>

**Beta is weighted more than standard deviation.** Beta gets the higher weight (0.7 vs 0.3) because it targets market risk, which diversification can't remove by itself. Standard deviation is already reduced later on by our picker and weight optimizer.

**Sudden drops and small companies get very large penalties.** The penalties are just arbitrarily large numbers to guarantee (most of the time) that a crashed or small-cap stock ranks way below the rest of the safer stocks, and will most likely be excluded from our ultimate portfolio. We only penalize the stocks, rather than dropping them from our list, in case future stages still need more stocks to meet minimum portfolio requirements (eg. 10 stock minimum), but these stay on only as a last resort choice.

</details>

**Every stock's risk score** from the notebook, safest first. The twelve in green made it into Portfolio B. PM and BMY scored well but their sectors already had four stocks. The five bars cut off at 2 had a sudden crash or are small companies, and their real scores are written on top.

<img src="docs/screenshots/risk-scores.png" alt="Bar chart of risk scores for every stock, safest first, with the twelve in Portfolio B in green, led by T.TO, KO and MO" width="100%">

### Stage 4: Pick the stocks

<img src="docs/animations/picker.svg" alt="Example: the safest stock swings 0.90 percent a day alone. Adding Stock A gives 0.86, Stock B 0.71 and Stock C 0.94, so Stock B is added and the search repeats" width="100%">

We start with the lowest-risk stock, then keep adding whichever one makes the whole portfolio calmest.

<details>
<summary><b>The picking rules</b></summary>
<br>

We start with the stock that has the lowest risk score. Then, one stock at a time, we add whichever remaining stock gives the lowest standard deviation for the new combined portfolio. Only stocks with a risk score below −0.5 (well below average risk) are considered at first, and at most 4 stocks can be coming from any one sector. The picker keeps adding stocks until no more stocks pass these limits. If that results in less than 10 stocks, the risk score cutoff is loosened in steps of 0.1, so riskier stocks can be considered slowly, and the riskiest stocks are only considered as a last resort to meet portfolio requirements.

</details>

This works because of diversification. When one stock tends to rise as another falls, their movements partly cancel out:

<img src="docs/animations/mixing.svg" alt="Example: two jumpy stocks that move in opposite directions make a much calmer line when half the money is in each" width="100%">

<details>
<summary><b>Why we made these choices</b></summary>
<br>

- **Choosing by portfolio std:** The std of a portfolio is not equal to the average of the stocks individual stds. It is usually less than this, which is the benefit of diversification, and this idea leads the whole picking process. How much lower depends on how the stocks move together (correlation): if one stock tends to rise when another falls, for instance if their industries react differently to the same news, their movements partly cancel out. By measuring the standard deviation of the combined portfolio at each step, the picker captures the benefits of these offsetting relationships, which cannot be seen just by looking at individual statistics of each stock alone.
- **Equal weighting combined portfolios:** At each step, we compute the std of an equal-weighted portfolio of the stocks chosen so far, plus the candidate. Early on, each new stock is a large share of this small portfolio, so the picker favours stocks that are stable on their own, setting up a core of stable stocks as a baseline. As more stocks are added, each new stock's share shrinks, so the picker focuses more on how the candidate correlates with the ultra safe stocks already chosen, to further reduce standard deviation.
- **Starting from lowest risk scored stock:** Adding a riskier stock to a stabler stock in a portfolio can raise the std of the overall portfolio, from the std of the stabler stock alone. To account for this, we start off with the lowest risk stock and add stocks one at a time, choosing the stock which gives us the lowest combined portfolio std at each round. Sometimes this increases or decreases the combined portfolio's std, but it is always the best option available at that step.
- **Score cutoff of -0.5:** Testing with the picker, we found that without a cutoff, it picks the riskiest stocks because they often offset the calmer ones. We want to avoid choosing these risky stocks too early, so we restrict the picker to safer ones first, with safer ones still possibly offsetting each other. Gradually loosening it ensures at least 10 stocks are chosen.
- **4 stocks per sector:** In the most restrictive case, we want at most 40% of 10 stocks in any sector. So this cap helps meet portfolio requirements (40% of 10 = 4). It also forces the portfolio to hold across industries and protect against sector-specific events/shocks (eg., regulation changes, outlook of an industry, etc.). This is added diversification and mitigation of business / non-systemic risk.

</details>

### Stage 5: Optimize the weights

<img src="docs/animations/optimizer.svg" alt="A one year window steps through three years of prices, 24 times. Each time the weights are adjusted to lower the swings, then all 24 results are averaged" width="100%">

The optimizer moves weight between stocks to lower the swings, tested over many one-year periods.

<details>
<summary><b>How the optimizer works</b></summary>
<br>

Starting from equal weights, the optimizer tries moving 1% weight from one stock to another. It makes the shift if it lowers overall portfolio volatility, theoretically if it was held over a 1 year period in the past. It keeps on doing this until the weights minimize volatility, computing the optimal weights for that 1 year hold. Then, it shifts by 1 month, to consider a new 1 year period, and does the same thing. Throughout the process, each stock keeps at least 2% weight, no stock can exceed 15%, and no sector can exceed 40%. If the weight change makes the portfolio's annual return (average over our sample) less than the inflation rate, it rejects that change. In the end, the average weights for each stock, as optimized for every 1 year period, is computed, giving final weights.

</details>

<details>
<summary><b>Why we made these choices</b></summary>
<br>

- **Trying many 1-year periods:** If we optimized for a single 1 year period, we would overfit to those events, and it would not reflect how the portfolio performs in the future, which has different events. Our strategy optimizes weights to work well across many different long-term periods.
- **2% minimum weight:** Prevents weights that completely eradicate stocks, by giving meaningless weights near 0%, and overly relying on a few core stocks. Keeping some weighting in these stocks, rather than 0%, also helps maintain some diversification.
- **Comparison to inflation rate:** Portfolio B aims to conserve as much money as possible, over a long period of time. If it just held completely unvolatile low growth stocks, which we try to achieve, it could still have a negative real rate of return, i.e. lose money due to inflation over time. So if theoretically a portfolio with 0 volatility could be obtained, it still wouldn't help conserve the value of the money, being as useless as cash at conserving it. So, we ensure that our weighted portfolio can beat the inflation rate in our historical sample to increase the chance that it can do this in the future. In our tests we found that our portfolio had very high nominal returns anyway due to markets / large cap stocks performing well, so this may not make much of an impact. However, if a truly low volatility portfolio is achieved with new tickers, real returns should be kept positive.

</details>

### Did it work?

**What it bought.** The final Portfolio B:

<img src="docs/screenshots/portfolio-b-holdings.png" alt="Portfolio B holdings: twelve stocks with price, shares, value and weight" width="100%">

<img src="docs/screenshots/portfolio-b-vs-equal.png" alt="Optimized weights against equal weights for Portfolio B" width="100%">

**How closely the stocks move together.** Lower numbers and greener cells mean their swings cancel out more.

<img src="docs/screenshots/correlations.png" alt="Correlation matrix of the twelve low-risk stocks" width="100%">

<sub>Output from running <code>main.ipynb</code> on December 24, 2026. Yahoo Finance revises past prices, so figures can differ slightly from the tables above.</sub>

Our weighting lowered the daily standard deviation from 0.74% to 0.65% compared to equal weighting, which is about 11% less volatile. Since Portfolio B defines risk as the standard deviation of daily returns, this shows our weighting helps achieve that goal. There was no trade-off in return either which was surprising to us. Our portfolio returned 72.8% over the three years vs 59.6% for equal weighting, which is 13.1 percentage points more. This makes sense since our optimizer moved weight away from the more volatile stocks, and in this period those weren't the best performers either. But we wouldn't expect this in every period or in the future. Normally we'd expect a trade-off, especially with a ticker list that includes more volatile, higher-growth stocks.

<details>
<summary><b>What the matrix shows, and overfitting</b></summary>
<br>

Looking at the correlation matrix of our selected stocks, none of the pairs had negative correlations. However, the portfolio includes several pairs with near-zero correlation, such as T.TO and LMT (0.012), RY.TO and MO (0.013), and TD.TO and MO (0.017). Since these stocks barely move together, their price swings partly cancel out, which lowers the portfolio's standard deviation further, showing that our picker captures this effect as intended.

Importantly, we did not optimize our weights to target one period. Instead we optimized them separately over 24 different overlapping one-year windows and averaged the results, so the weights aren't tuned to one specific period. This reduces the risk that our results are overfitted to one singular period, which makes it more likely the portfolio has low volatility in other periods. We also chose our stocks using beta, past crashes and market cap, not standard deviation alone. However, since our statistics and weights all come from this same historical data, historical results don't guarantee future performance.

</details>

### What could go wrong

<details>
<summary><b>Risks and limits</b></summary>
<br>

- **Tested on the data it was built from:** the optimizer compares each one-year window against inflation using returns averaged over all three years, and we measure results on those same years. The numbers are in-sample, so expect weaker ones on new data.

- **The past may not represent the future:** All of our stats come from 1 period of past data, for simplification. For instance, the data does not include a full market crisis like 2008, which could be good for informing how this portfolio would perform in such a severe downturn, as this is a long-term portfolio and strategy. Our beta-based ranking can reduce this risk but cannot completely remove market risk.

- **Concentration in sectors:** Our portfolio in testing ended up with many stocks in consumer staples, healthcare, large banks, and telecom. For example, we hold three Canadian stocks, T.TO, RY.TO, TD.TO, which make up about 43% of the portfolio and all depend on the Canadian economy and interest rates, so a Canadian market downturn would cause declines in all of them together. Similarly, our healthcare stocks (ABT, PFE, ABBV, MRK) could all be hurt by the same event.

- Many of our holdings are US stocks, so their CAD value depends on the USD/CAD exchange rate. An increase in the Canadian dollar would lower the CAD value of these positions even if their US prices didn't change.

- **Crash potential:** a stock that has never plummeted quickly in the past still has the potential to do so in the future, and any of the stocks chosen could plummet in the future unexpectedly.

- **Equal weight selection:** Our picker algorithm uses equal weights to decide stocks to combine into portfolio next. This may overlook stocks that can outperform others at a non-equal weight, or can deliver a better opposite directional benefit when weighted a lower amount. But realistically, it would be really hard to implement dynamic weight considerations here, given portfolio restrictions and an unknown number of stocks we will have in the final portfolio.

</details>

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
