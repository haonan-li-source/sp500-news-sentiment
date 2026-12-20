[English](README.md) | [简体中文](README.zh-CN.md)

# Does Financial News Sentiment Move the S&P 500?

[S&P 500 News Sentiment Capstone Report (PDF)](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/sp500-capstone-report.pdf) · [Open the interactive dashboard](https://haonan-li-source.github.io/lihaonan.github.io/demos/sp500-sentiment/)

This five-person capstone tested whether daily financial-news sentiment adds useful information for next-day S&P 500 direction and returns. The project uses time-aware evaluation and reports weak or unstable signals directly instead of selecting only favorable backtests.

![Overview of the S&P 500 news-sentiment research dashboard](site/assets/figures/dashboard-overview.png)

*The project dashboard brings the research question, sample scale, strongest reported results, and the central caution into one view.*

## Data and methods

- 19,127 raw headline observations from January 2008 to March 2024.
- 18,153 cleaned headline rows and 3,506 daily market observations.
- Dictionary sentiment, VADER, FinBERT, and LDA topic features.
- FRED market context, including volatility, rates, inflation, unemployment, and recession indicators.
- Logistic regression and XGBoost for next-day direction.
- Training before 2020, validation in 2020-2021, and testing from 2022 through March 2024.
- Threshold scans, market-regime analysis, and backtests with explicit trading assumptions.

## Main conclusion

The evidence is mixed and mostly cautious. Some finance-specific sentiment features appear useful in selected periods, but classification accuracy remains near chance, return models show limited improvement over a historical-mean benchmark, and strategy performance changes materially with market regime, threshold choice, and transaction assumptions.

The strongest balanced accuracy was 51.4%. In one reported test-period backtest, the FinBERT logistic strategy returned 13.1%, compared with 7.0% for buy-and-hold. It was invested on 64.8% of days, made 134 position changes, had a maximum drawdown of 15.2%, and produced a reported Sharpe ratio of 0.453; buy-and-hold had a 25.4% maximum drawdown and a Sharpe ratio of 0.261. These figures describe one selected test configuration and are presented with threshold, regime, and transaction-cost sensitivity rather than as evidence of a stable trading edge.

## Prediction behavior

The continuous-return model captured some broad directional shifts but substantially smoothed short-term volatility. The gap between the rolling prediction and realized return reinforces the main conclusion: headline sentiment alone does not provide a reliable next-day forecasting signal.

<p align="center">
  <img src="site/assets/figures/fig9_return_model_predictions.png" alt="Rolling actual and predicted next-day S&P 500 returns" width="900">
</p>

<p align="center"><em>Twenty-day rolling means of realized and predicted next-day returns on the held-out test period.</em></p>

## Explore the results

The interactive dashboard includes sentiment-method comparisons, test ROC curves, regime-level returns, robustness checks, and return-model predictions.

- [My contribution](docs/contribution.md)

## My contribution

My primary role was evaluation lead: I was responsible for threshold analysis, market-regime evaluation, backtest assessment, and explaining the limits of the predictive results. I also participated in the team's data-processing and modeling discussions, result interpretation, and final integration. The sentiment models and end-to-end pipeline were completed collaboratively rather than by one person.

## Project materials

The repository provides the complete report, aggregate figures, and an interactive summary of the prediction, threshold, market-regime, and backtest results.

