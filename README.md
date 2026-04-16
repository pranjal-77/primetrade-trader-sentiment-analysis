# Trader Performance vs Market Sentiment
### Primetrade.ai — Data Science Intern Assignment

---

## 📌 Overview

This project analyzes how Bitcoin market sentiment (Fear/Greed) influences trader behavior and performance on the Hyperliquid exchange. The goal is to uncover actionable patterns that can inform smarter trading strategies.

---

## 📂 Repository Structure

```
├── trader_sentiment_analysis.ipynb   # Main analysis notebook
├── README.md                         # This file
├── fear_greed.csv                    # Sentiment dataset (add manually)
├── hyperliquid_trades.csv            # Trader dataset (add manually)
└── charts/                           # Output charts (auto-generated)
    ├── chart1_pnl_vs_sentiment.png
    ├── chart2_cumulative_pnl.png
    ├── chart3_behavior_vs_sentiment.png
    ├── chart4_segment_performance.png
    ├── chart5_heatmap_leverage_scatter.png
    ├── chart6_elbow.png
    ├── chart7_cluster_archetypes.png
    └── chart8_feature_importance.png
```

---

## ⚙️ Setup & How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/trader-sentiment-analysis.git
cd trader-sentiment-analysis
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Add datasets
Download the two datasets and place them in the root folder:
- `fear_greed.csv` — [Bitcoin Fear/Greed Index](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf)
- `hyperliquid_trades.csv` — [Hyperliquid Trader Data](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs)

### 4. Run the notebook
```bash
jupyter notebook trader_sentiment_analysis.ipynb
```
Run all cells top to bottom. Charts are auto-saved to the working directory.

---

## 🔍 Methodology

1. **Data Cleaning** — Removed duplicates, handled missing values, converted timestamps to UTC date
2. **Merging** — Joined trader data with sentiment on daily date granularity (inner join)
3. **Feature Engineering** — Computed daily PnL, win rate, trade count, leverage distribution, and long/short ratio per account per day
4. **Segmentation** — Split traders into 3 segment pairs: High/Low Leverage, Frequent/Infrequent, Consistent Winners/Inconsistent
5. **Clustering (Bonus)** — K-Means on 5 trader-level features to discover 4 behavioral archetypes
6. **Predictive Model (Bonus)** — Random Forest classifier to predict next-day profitability using sentiment + behavioral features

---

## 💡 Key Insights

| # | Insight |
|---|---------|
| 1 | Greed days yield **higher average PnL and win rates** across all trader segments |
| 2 | Drawdown periods (negative PnL runs) **strongly correlate** with Fear-labelled days |
| 3 | Traders **paradoxically increase leverage** during Fear days, amplifying losses |
| 4 | High-leverage traders suffer **disproportionately** on Fear days vs low-leverage peers |
| 5 | Consistent winners maintain **stable PnL regardless of sentiment** — their strategies are sentiment-agnostic |
| 6 | Sentiment (`is_fear` flag) is a **top-3 predictor** of next-day profitability in the RF model |

---

## 🚀 Strategy Recommendations

### Strategy 1 — Fear Day Leverage Cap
> **Rule:** When sentiment = Fear, cap leverage at **3x** for all traders; reduce to **2x** for traders whose rolling average leverage exceeds 5x.  
> **Target:** High-leverage segment  
> **Expected benefit:** Limits loss amplification during high-risk market conditions

### Strategy 2 — Greed Day Momentum
> **Rule:** When sentiment = Greed, frequent traders should increase trade frequency by ~20–30% and maintain a long ratio > 0.65.  
> **Target:** Frequent trader segment  
> **Expected benefit:** Captures momentum during bullish sentiment windows without over-exposing infrequent traders

### Strategy 3 — Consistent Winner Guardrail
> **Rule:** Flag any trader whose leverage or trade frequency deviates from their personal 30-day baseline by > 2 standard deviations on Fear days. Trigger a soft alert or auto-reduce position size.  
> **Target:** All traders (risk guardrail system)  
> **Expected benefit:** Reduces impulsive, sentiment-driven behavior that leads to outsized losses

---

## 📊 Trader Archetypes (Clustering)

| Archetype | Characteristics |
|-----------|----------------|
| 🏆 Disciplined Profiteer | High win rate, stable PnL, moderate leverage |
| 💣 Reckless Risk-Taker | High leverage, negative average PnL |
| ⚡ High-Frequency Scalper | Many trades, moderate win rate |
| 🐢 Passive / Infrequent Trader | Few trades, low leverage, inconsistent outcomes |

---

*Submitted for Primetrade.ai Data Science Intern — Round 0 Assignment*
