# Trader Behavior vs. Market Sentiment Analysis
---------

## Project Overview
This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader behavior using historical trading data from the Hyperliquid exchange. The goal is to identify how market psychology influences trading performance, leverage usage, and risk-taking.

## Key Features
- **Data Aggregation:** Aggregates raw exchange data by `Order ID` to analyze unique trading decisions rather than individual trade fills.
- **Sentiment Mapping:** Merges daily Fear & Greed Index values with trader-level metrics.
- **Performance Analysis:** Explores PnL volatility and trader aggressiveness across different sentiment regimes (Extreme Fear to Extreme Greed).
- **Commercial Insights:** Provides actionable recommendations for trading desks based on sentiment-aware risk management.

## Tech Stack
- **Python** (Pandas, NumPy)
- **Visualization:** Seaborn, Matplotlib
- **Environment:** Google Colab / Jupyter Notebook

## Key Findings
- **Risk Sensitivity:** Trader PnL volatility spikes during extreme sentiment phases.
- **Behavioral Shifts:** There is a noticeable shift in trade frequency and size when market sentiment moves into "Greed" territory.
- **Strategic Value:** Sentiment serves as a powerful contextual risk overlay rather than just a directional signal.

## How to Use
1. Clone the repository: `git clone https://github.com/YOUR_USERNAME/Trader-Behavior-Sentiment-Analysis.git`
2. Ensure you have the datasets (`historical_data.csv` and `fear_greed_index.csv`) in the root directory.
3. Run the Jupyter Notebook to view the full analysis and visualizations.
