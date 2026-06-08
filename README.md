# 📊 Bitcoin Market Sentiment vs Trader Performance Analysis

## 🧠 Objective

This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance using historical Hyperliquid trading data.

The goal is to identify how sentiment influences profitability, trading behavior, and decision-making patterns.

---

## 📁 Datasets Used

### 1. Bitcoin Fear & Greed Index

* Date
* Sentiment Classification (Fear, Greed, Extreme Fear, Extreme Greed, Neutral)
* Sentiment Value

### 2. Hyperliquid Trader Data

* Trade execution details
* Position direction (Long/Short)
* Execution price & size
* Closed PnL
* Fees
* Timestamp data

---

## ⚙️ Methodology

* Data loading and inspection
* Missing value analysis (none found)
* Date standardization
* Dataset merging on trade date
* Exploratory Data Analysis (EDA)
* Sentiment-based performance evaluation
* Trader behavior analysis

---

## 📊 Key Findings

* Extreme Greed showed the highest profitability (Avg PnL ≈ 67.89) and highest win rate (46.49%).
* Fear periods had the highest trading activity (61,837 trades), indicating increased participation during uncertainty.
* Fear outperformed Greed in both profitability and win rate.
* Traders opened more long positions during Fear, suggesting contrarian buying behavior.
* Neutral and Extreme Fear periods showed relatively weaker performance.

---

## 📌 Conclusion

Market sentiment has a clear relationship with trading performance and behavior. Extreme Greed conditions are associated with better trader outcomes, while Fear periods drive higher trading activity. These insights suggest that sentiment indicators can be valuable for improving trading strategies and decision-making.
