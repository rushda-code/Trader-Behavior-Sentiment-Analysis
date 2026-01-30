# Trader Behavior vs Market Sentiment Analysis
-------

## Project Overview

This repository contains a comprehensive data analysis of the relationship between Bitcoin market sentiment (as measured by the Fear and Greed Index) and active trader performance on the Hyperliquid exchange. The project focuses on identifying behavioral patterns, risk-taking tendencies, and profitability across different market psychological regimes.

## Data Processing Methodology

To ensure high-fidelity analysis, the following technical steps were implemented:

* **Order ID Aggregation**: Raw exchange data often contains multiple entries for a single order fill. This project aggregates records by `Order ID` to analyze unique trading decisions, preventing statistical skew from high-frequency execution data.
* **Temporal Alignment**: Trading timestamps were normalized to a daily format to allow for precise merging with the Fear and Greed Index daily records.
* **Feature Engineering**: Variables such as total order size, net fee impact, and realized PnL were calculated at the decision level to evaluate performance more accurately.

## Commercial Insights and Strategic Recommendations

The analysis identified specific opportunities for institutional-grade trading improvements:

1. **Sentiment-Based Risk Scaling**
PnL volatility was observed to increase significantly during Extreme Greed and Extreme Fear phases. It is recommended to implement a dynamic risk-multiplier that automatically reduces position sizes or tightens stop-losses when the sentiment index exceeds 80 or drops below 20 to protect against market exhaustion.
2. **Counter-Cyclical Overtrading Strategy**
Trade frequency spikes during Greed phases without a proportional increase in net profitability, suggesting retail overtrading. A mean-reversion strategy could be deployed during these peaks to capture liquidity provided by over-leveraged market participants.
3. **Liquidity Provision during Fear Regimes**
Trading activity tends to decrease during Fear periods, leading to thinner order books. Market-making strategies can be optimized to provide liquidity during these phases where wider spreads offer higher fee-capture potential for the desk.
4. **Internal Behavioral Dashboarding**
Sentiment should be utilized as a Contextual Risk Overlay rather than a Directional Signal. Developing an internal dashboard to alert traders when their individual behavioral metrics (leverage/frequency) diverge from broader market sentiment can help prevent emotional decision-making.

## Tech Stack

* **Language**: Python
* **Data Libraries**: Pandas, NumPy
* **Visualization Libraries**: Matplotlib, Seaborn
* **Environment**: Google Colab / Jupyter

## How to Navigate this Repository

1. **Notebook**: `Trader_Behavior_Sentiment_Analysis.ipynb` contains the full source code, data cleaning logic, and visualizations.
2. **Datasets**: Ensure that `historical_data.csv` and `fear_greed_index.csv` are present in the same directory as the notebook.
3. **Findings**: Review the Final Conclusions cell in the notebook for a detailed breakdown of the statistical results.

---
