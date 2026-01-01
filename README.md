# Trader Behavior Insights Using Market Sentiment

## Assignment Overview
This project analyzes the relationship between trader performance and Bitcoin market sentiment (Fear vs Greed).
The objective is to uncover behavioral patterns that can help drive smarter trading strategies.

## Datasets Used
1. Bitcoin Market Sentiment Dataset (Fear & Greed Index)
   - Columns: Date, Classification (Fear / Greed)

2. Historical Trader Data (Hyperliquid)
   - Includes trader account, trade size, side, timestamps, and closed profit/loss (PnL)

## Methodology
- Loaded and cleaned both datasets using Python and Pandas
- Standardized date formats and handled missing values
- Merged trader data with sentiment data on date
- Analyzed trader profitability and win rates during Fear and Greed phases

## Key Findings
- Traders perform better during Greed phases with higher average profitability
- Fear phases are associated with lower win rates and increased losses
- Market sentiment significantly impacts trader behavior and outcomes

## Business Insights
Understanding sentiment-driven behavior can help traders and platforms adjust risk exposure, leverage, and strategies during high-fear or high-greed market conditions.

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Conclusion
Market sentiment plays a crucial role in trading performance. Incorporating sentiment indicators can improve decision-making and risk management in crypto trading.