# Portfolio Optimization & Risk Analytics

**Mohammad Golam Wahid** · Quantitative finance · Historical backtest · 2016–2025

**Can mathematical portfolio optimisation outperform a simple equal-weighted strategy?**

In this test, a 50/50 split between Berkshire Hathaway and the S&P 500 grew $100 to **$396.53** before costs. It achieved the highest compound growth and Sharpe ratio. Minimum variance had a different advantage. Its largest decline measured at year-end was **4.40%**, compared with **7.05%** for equal weights.

## Purpose

A portfolio manager can use historical data to choose an allocation or simply divide the money equally. This study tests whether estimating weights improves results in the following year and examines what those estimates cost in trading and concentration.

## Results at a glance

Each strategy started with $100 at the end of 2015. Figures below exclude fees and taxes.

| Strategy | End of 2025 | Annual compound growth | Annual volatility | Sharpe ratio | Maximum year-end drawdown |
|---|---:|---:|---:|---:|---:|
| Equal weight | $396.53 | 14.77% | 11.51% | 1.33 | −7.05% |
| Minimum variance | $385.32 | 14.44% | 12.52% | 1.20 | −4.40% |
| Maximum Sharpe | $357.64 | 13.59% | 12.07% | 1.18 | −7.05% |


## Three ways to understand the comparison

### Beginner — Why start with a 50/50 split?

Imagine putting $50 into each investment. If one rises faster, it becomes a larger part of the portfolio. Equal weighting restores the original split each January. This simple rule gives the other strategies a benchmark to beat.

### Intermediate — Why did the lowest volatility and smallest drawdown come from different strategies?

Volatility measures how widely returns vary. Drawdown measures the fall from a previous peak. In 2022 the minimum-variance portfolio had 62% in Berkshire, which gained 4%, and 38% in the index, which lost 18.1%. The portfolio lost 4.40%. The 50/50 mix lost 7.05%. Across all ten years, however, minimum variance had more variable returns.

### Advanced — Why can the highest estimated Sharpe ratio disappoint?

The optimiser selected weights using six annual observations at a time. A small change in estimated returns can shift the preferred allocation substantially. In 2023 both optimisers chose 100% Berkshire. Each earned 15.80%, while equal weights earned 21.05%. A concentrated position can amplify estimation errors.

## Inputs, process and outputs

**Inputs** · Annual percentage changes in Berkshire Hathaway’s per-share market value and S&P 500 returns including dividends, in US dollars, from 2010 to 2025. The working data come from the [Berkshire Hathaway 2025 shareholder letter performance table](https://www.berkshirehathaway.com/letters/2025ltr.pdf).

**Process**

1. Use 2010–2015 returns to choose the allocation for 2016. Consider 101 mixes from 0% to 100% Berkshire in one percentage point increments, with the rest in the index. No short selling or borrowing.
2. Select the mix with the lowest sample variance and the mix with the highest historical Sharpe ratio. Use a zero risk-free rate for both selection and evaluation. Under this assumption the Sharpe ratio is the arithmetic mean annual return divided by its sample standard deviation.
3. Hold each portfolio for one year. Move the six-year window forward and repeat through 2025. Each decision uses only prior years.
4. Compare the ten realised returns with the annually rebalanced 50/50 benchmark. Include the initial $100 when measuring declines from previous year-end peaks.

**Outputs** · Annual weights, realised returns, wealth paths, volatility, Sharpe ratios, drawdowns, concentration and sensitivity to trading costs.

## Efficient frontier


The efficient frontier shows the highest estimated return available at each risk limit on the allocation grid. For 2025, minimum variance chose 96% Berkshire and maximum Sharpe chose 83%. Their subsequent returns were 11.18% and 12.09%, respectively. Equal weights earned 14.40%. The curve describes the preceding six years. It cannot guarantee the next year's outcome.

## Concentration and trading costs

| Strategy | Average largest allocation | Average one-way turnover | Growth at 10 bps | Growth at 50 bps |
|---|---:|---:|---:|---:|
| Equal weight | 50.0% | 2.28% | 14.77% | 14.76% |
| Minimum variance | 87.4% | 11.29% | 14.43% | 14.38% |
| Maximum Sharpe | 85.1% | 17.29% | 13.57% | 13.50% |

The largest allocation is the bigger of the two starting weights, averaged over ten years. Turnover measures how much of the portfolio must move between investments after prices change. It averages the nine annual resets, excluding initial purchase and final liquidation.

The last two columns show annual compound growth under hypothetical costs. At 10 basis points, moving $1,000 costs $1. The model charges once on the amount moved before the next holding period. Neither cost scenario changed the ranking.

<details>
<summary>Inspect annual allocations and returns</summary>

Weights are starting percentages in Berkshire. All returns are percentages before costs.

| Year | Min variance weight | Max Sharpe weight | Equal return | Min variance return | Max Sharpe return |
|---|---:|---:|---:|---:|---:|
| 2016 | 0 | 0 | 17.7 | 12.0 | 12.0 |
| 2017 | 0 | 0 | 21.85 | 21.8 | 21.8 |
| 2018 | 0 | 0 | -0.8 | -4.4 | -4.4 |
| 2019 | 0 | 35 | 21.25 | 31.5 | 24.325 |
| 2020 | 36 | 33 | 10.4 | 12.64 | 13.12 |
| 2021 | 48 | 11 | 29.15 | 29.132 | 28.799 |
| 2022 | 62 | 50 | -7.05 | -4.398 | -7.05 |
| 2023 | 100 | 100 | 21.05 | 15.8 | 15.8 |
| 2024 | 100 | 97 | 25.25 | 25.5 | 25.485 |
| 2025 | 96 | 83 | 14.4 | 11.18 | 12.09 |

</details>

## Limitations and roadmap

The sample contains just ten test years. Berkshire is itself part of the index, so the two positions overlap. The largest allocation measures concentration between the two investments only. Annual observations miss losses and recoveries within a year. The study excludes taxes, fund tracking differences and actual execution prices.

Next steps are to repeat the study with monthly observations, test a broader set of assets, introduce position limits and compare results using historical risk-free rates.

## Research scope

This public repository presents the research and findings. Source code is maintained separately and is outside the scope of this README.

For academic research purposes only. Numerical figures may vary based on market conditions. Historical performance does not guarantee future results.
