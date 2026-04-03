# 📊 Crypto Market Sentiment Analysis Project

## Overview

This project analyzes the relationship between **Bitcoin market sentiment (Fear & Greed Index) and trader performance using historical trading data.

The goal is to uncover patterns between market emotions and trading outcomes, and to derive insights for better trading strategies.

---

## Datasets Used

### 1. Bitcoin Market Sentiment Dataset

* Columns: `Date`, `Classification (Fear/Greed)`
* Represents overall market sentiment

### 2. Historical Trader Data (Hyperliquid)

* Columns include:

  * Account
  * Coin
  * Execution Price
  * Size
  * Side (Buy/Sell)
  * Closed PnL
  * Timestamp
  * etc.

---

## Steps Performed

1. Data Loading
2. Data Cleaning

   * Renamed columns
   * Converted date formats
3. Feature Engineering

   * Extracted date from timestamps
4. Data Merging

   * Merged trading data with sentiment data on date
5. Data Analysis

   * Sentiment vs Profit
   * Buy vs Sell behavior
   * Coin-wise performance
   * Win rate analysis

---

## Key Insights

* Traders perform more consistently during Fear market conditions
* Greed phases show higher volatility and increased losses
* Emotional trading leads to poor performance
* Disciplined strategies outperform impulsive decisions
* Market sentiment can be used as a signal for better entry/exit

---

## Strategy Suggestions

* Buy during Fear phases (better entry opportunities)
* Avoid overtrading during Greed phases
* Use proper risk management strategies
* Follow data-driven decision making instead of emotions

---

##  Risk vs Reward Analysis

| Market Condition | Risk Level | Reward Stability |
| ---------------- | ---------- | ---------------- |
| Fear             | Low        | Stable           |
| Greed            | High       | Unstable         |

---

##  Conclusion

Market sentiment plays a significant role in trading performance.
Understanding Fear and Greed patterns can help traders make smarter and more informed decisions.

---

## Dataset Links

* Historical Data: https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view
* Fear & Greed Index: https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib / Seaborn
* Jupyter Notebook

---

## Author

TULSI GUPTA

---
