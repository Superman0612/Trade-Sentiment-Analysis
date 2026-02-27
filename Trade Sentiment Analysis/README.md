# Trader Performance vs Market Sentiment Analysis

## 📌 Objective

This project analyzes how Bitcoin market sentiment (Fear vs Greed) influences trader behavior and performance on Hyperliquid.

The goal is to identify behavioral shifts, performance differences across sentiment regimes, and propose actionable trading insights.

---

## 📊 Datasets Used

1. Bitcoin Fear & Greed Index (Daily Sentiment)
2. Hyperliquid Historical Trade Data (~211K trades)

---

## 🛠️ Methodology

### 1. Data Preparation
- Cleaned and standardized timestamp formats
- Identified correct trade timestamp column (`timestamp_ist`)
- Extracted daily-level date for alignment
- Merged trade data with daily sentiment data
- Ensured zero missing sentiment labels

### 2. Feature Engineering
- Trade-level PnL
- Win indicator
- Trade size (risk proxy)
- Trade frequency
- Long/Short bias

### 3. Sentiment-Based Analysis
Compared:
- Average & Median PnL
- Win Rate
- Trade Frequency
- Position Bias (Long/Short)

### 4. Trader Segmentation
- High vs Low exposure traders
- High vs Low frequency traders
- Consistent vs Volatile traders

### 5. Predictive Modeling (Bonus)
A Logistic Regression model was trained to predict trade profitability using:
- Fear & Greed index
- Trade size
- Fee
- Trade direction

---

## 🔍 Key Insights

- Trader behavior shifts significantly during Fear vs Greed regimes.
- Trade frequency increases during Greed periods.
- Larger exposure trades exhibit higher volatility during Fear.
- Sentiment and behavioral features contain measurable predictive signals.

---

## 🚀 Strategy Recommendations

1. Reduce exposure during Fear regimes for high-risk traders.
2. Avoid overtrading during Greed periods.
3. Apply sentiment-aware position sizing rules.

---

## 📈 Model Performance

Logistic Regression Accuracy: XX%

The model shows moderate predictive power, suggesting that sentiment influences short-term profitability.

---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies: