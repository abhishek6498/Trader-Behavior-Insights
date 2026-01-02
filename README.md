# 📊 Trader Performance vs Market Sentiment Analysis

This project analyzes **how trader behavior and performance change with market sentiment**  
using two real-world datasets:

1️⃣ **Bitcoin Market Sentiment (Fear & Greed Index)**  
2️⃣ **Historical Trader Transaction Data (Hyperliquid)**  

The goal is to **uncover patterns** and provide insights that can help build  
smarter and more data-driven trading strategies.

---

## 🎯 Objective

> Explore the relationship between **trader performance** and **market sentiment**,  
> uncover hidden behavior patterns, and derive insights that can guide  
> better trading decisions.

---

## 📁 Datasets Used

### 1️⃣ Bitcoin Market Sentiment Dataset
Contains market psychology indicators.

| Column        | Description                                      |
|--------------|--------------------------------------------------|
| `date`       | Date of the sentiment reading                     |
| `classification` | Fear / Greed / Neutral / Extreme Fear / Extreme Greed |

---

### 2️⃣ Hyperliquid Trader Dataset
Historical trading behavior logs.

| Column | Description |
|--------|------------|
| Account | Unique trader identifier |
| Coin | Cryptocurrency traded |
| Execution Price | Price at which trade executed |
| Size Tokens | Number of tokens traded |
| Side | BUY / SELL |
| Start Position | OPEN / CLOSE |
| Direction | Long or Short |
| Closed PnL | Profit/Loss realized |
| Fee | Trading fee paid |
| Timestamp IST | Trade execution time |

---

## 🧪 Approach & Workflow

✔ Load and clean both datasets  
✔ Convert time formats and align dates  
✔ Merge datasets on trade date  
✔ Feature engineering (loss flags, buy indicators, etc.)  
✔ Statistical testing (t-tests, ANOVA)  
✔ Visual exploration & interpretation  

---

# **Final Report**

### **Assumptions Tested**
1. Traders perform better during greed periods  
2. Traders take larger positions during extreme sentiment  
3. Losing trades cluster during greed  
4. Traders buy more during greed or extreme greed  
5. Traders pay more fee during greed or extreme greed  

> Each assumption was tested using descriptive statistics, visualization,  
> and statistical tests (t-test / ANOVA).

---

### **Results & Insights**

1️⃣ **Performance is highest during Greed/Extreme Greed**  
   and lowest during Extreme Fear — indicating stronger profitability in optimistic markets.

2️⃣ **Traders take larger positions during Fear**,  
   suggesting high-risk “dip-buying” behavior in pessimistic conditions.

3️⃣ **Losing trades peak during Greed**,  
   showing that moderate optimism may lead to overconfidence.

4️⃣ **Buy activity does not increase during Greed**,  
   implying more contrarian buying during Fear.

5️⃣ **Trading fees are highest during Fear** and lowest during Extreme Greed,  
   meaning trading becomes costlier and more frequent when sentiment is negative.

---

### **Actionable Takeaways for Trading Strategies**

✔ Long strategies may perform better during **Greed/Extreme Greed**  
✔ Contrarian entries during **Fear** can be profitable — but risk is elevated  
✔ Avoid aggressive trading during **Fear** due to higher fees and loss probability  
✔ Trend-following strategies may work better during **Extreme Greed** phases  

---

## 📊 Tools & Libraries

```bash
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy
