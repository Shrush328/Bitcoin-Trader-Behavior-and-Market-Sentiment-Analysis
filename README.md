# 📊 Bitcoin Market Sentiment & Trader Behavior Analysis

## 📘 Objective

The goal of this project is to explore the relationship between **trader behavior** and **market sentiment (Fear/Greed)** in the Bitcoin market. Specifically, we aim to:

- Identify whether **certain trade types** perform better in Fear or Greed conditions
- Discover **consistent trader profitability patterns** across sentiments
- Segment traders into **clusters based on risk and efficiency profiles**

---

## 📂 Data Sources

### 1. **Bitcoin Market Sentiment Dataset**
- `date`: Date of sentiment reading
- `classification`: Market sentiment label (`Fear` or `Greed`)
- `value`: Numeric sentiment index

### 2. **Hyperliquid Trader Data**
- Over 211,000 trades with the following key columns:
  - `Execution Price`, `Size USD`, `Closed PnL`
  - `Side` (Long/Short), `Account` (unique trader ID)
  - `Timestamp`, `Start Position`, `Direction`, `Fee`

---

## 🧹 Data Preprocessing

- Timestamps converted to `date` format
- Merged sentiment and trade datasets using the `date` column
- Engineered new features:
  - **Volume** = `Size` × `Execution Price`
  - **Efficiency** = `PnL` / `Volume`
  - Profitability flags, trade size categorization
- Removed invalid/missing entries
- ✅ Final dataset clean and analysis-ready

---

## 📈 Exploratory Data Analysis (EDA)

### 1️⃣ Trade Side Bias: Long vs Short in Fear vs Greed
- Compared **average PnL** for Long and Short trades across sentiment types
- Visuals: Line plot, bar plot, pie chart

**Insight**:  
- 🟥 Short trades yielded better profits during **Fear**
- 🟩 Long trades were more profitable during **Greed**

---

### 2️⃣ Consistent Trader Behavior Across Sentiments
- Analyzed average PnL per trader in each sentiment
- Identified top performers and their bias toward Fear or Greed

**Insight**:  
- Many traders showed **consistent performance preference** in either Fear or Greed
- Most **profitable traders** thrived under **Fear** conditions

---

### 3️⃣ Clustering Traders by Behavior
- Applied **KMeans (k=3)** using features: PnL, Efficiency, Size USD
- Visualized clusters with pie charts and line plots

**Insight**:
- **Cluster 0**: High efficiency, low volume — 🟢 *Conservative but profitable*
- **Cluster 1**: High volume, high risk — 🔴 *Aggressive behavior*
- **Cluster 2**: Average profit and mixed strategies — 🟡 *Moderate/Neutral*

---

## 📉 Additional Analyses

- **Trade Volume vs Sentiment**
- **Profit Contribution by Trade Side**
- **Account-wise Directional Trade Distribution**

---

## 📌 Key Findings

| Observation                    | Insight                                                 |
|-------------------------------|----------------------------------------------------------|
| Trade direction matters       | Short trades perform better in Fear markets             |
| Trader sentiment bias exists  | Traders often show consistent performance in one sentiment |
| Clustering reveals profiles   | Clear separation of traders into safe, risky, or neutral |
| Sentiment influences strategy | Profitability and volume vary by market sentiment       |

---

## ✅ Next Steps & Suggestions

- **Predictive Modeling**: Train a model to classify trader behavior using features like sentiment, trade size, and direction.
- **Time-Series Analysis**: Explore temporal shifts in performance (weekly/monthly).
- **More Sentiment Data**: Integrate external signals like news or social media sentiment.

---

