# UPI Fraud Analytics Dashboard (Power BI)

An interactive Power BI dashboard that analyses UPI payment transactions to find **when, where and how fraud happens**, and tests how well a simple rule-based risk score could block it.

## Business Problem
UPI makes payments instant, which also makes fraud fast. A bank's fraud team needs to answer:
- How much fraud is there, and where is it concentrated (time, amount, bank, transaction type)?
- Can simple rules catch most fraud without blocking too many genuine customers?
- Which transactions should an analyst review first?

## Dataset
- **Source:** [ColdHearted/fraud_detection on Hugging Face](https://huggingface.co/datasets/ColdHearted/fraud_detection)
- **Size:** about 19.9K rows before cleaning, 10K rows after cleaning
- **Period:** about June to September 2025
- **Fields:** timestamp, sender and beneficiary UPI IDs, amount, transaction type, new-device flag, amount deviation from the user's average, transaction counts in 24 hours, and a fraud label (`fraud_flag`)
- **Note:** The data looks synthetic or balanced (the fraud share is much higher than in real life). Treat the insights as a **demonstration of method**, not as real-world fraud statistics. Please check the dataset card for its licence before reusing it.

## Dashboard Pages

| Page | What it shows |
|---|---|
| **1. Executive Overview** | KPI cards (Total Txns, Fraud Txns, Fraud Rate, Fraud Amount, Avg Fraud Ticket), fraud rate trend by date, fraud rate by transaction type and by sender bank, slicers for bank, transaction type and weekday |
| **2. Fraud Patterns** | Heatmap (matrix) of fraud rate by weekday and time slot, fraud rate by amount band and by device type (new vs existing), decomposition tree (fraud by type, time slot and bank) |
| **3. Fraud Rule Simulator** | A risk-threshold slider with live Flagged, Fraud Caught, False Alarms, Missed Fraud, Precision and Recall, a risk-band chart, and an auto-updating summary sentence |
| **4. Investigation** | A drill-through page. Right-click a bank or transaction type on another page to see the highest-risk transactions (risk score 50 or more), with masked user IDs |

**[Add screenshots: Fraud Patterns, Simulator, Investigation]**

## Data Preparation (Power Query)
- Set correct data types and removed duplicate rows
- Renamed columns to clean, consistent names
- Replaced the placeholder value `99999` in "time since last transaction" with null
- Extracted the **sender bank** from the UPI ID handle (HDFC, SBI, ICICI, Axis, Yes Bank)
- Created **Hour**, **TxnDate** and a **Status** column (Fraud / Legit)
- Masked user IDs (`UserMasked`) so full IDs are not shown in the report

## Data Model
Star-style model with the **Transactions** fact table connected to:
- **DimDate** (calendar table with weekday and week)
- **DimHour** (hour 0 to 23 with time slot: Night, Morning, Afternoon, Evening)

## Key DAX

**Measures:** Total Txns, Fraud Txns, Fraud Rate, Total Amount, Fraud Amount, Avg Fraud Ticket, Night Fraud Rate, New Device Fraud Rate, Flagged, Fraud Caught, False Alarms, Missed Fraud, Precision, Recall, Simulator Summary, Selected Bank

**Calculated columns:** Amount Band, Device Type, Time Slot, Risk Score, Risk Band

**Risk Score (rule-based, max 100):** points are added for a large amount, night-time (12 to 6 AM), a new device, multiple transactions in 24 hours, and a large deviation from the user's usual amount.

```DAX
Fraud Rate = DIVIDE([Fraud Txns], [Total Txns])

Precision = DIVIDE([Fraud Caught], [Flagged])

Recall = DIVIDE([Fraud Caught], [Fraud Txns])
```

## The Fraud Rule Simulator
Move the slider to set a "block" threshold for the risk score. The page then shows the trade-off a bank faces:
- **Lower threshold:** more fraud caught (higher recall), but more genuine customers blocked (lower precision)
- **Higher threshold:** fewer false alarms, but more fraud slips through

## Key Insights
> Fill these in from your own dashboard. Keep only what your charts clearly show.
1. Fraud rate is highest in [time slot / weekday].
2. [Amount band] transactions have the highest fraud rate.
3. Transactions from a [new device] show a fraud rate of [X]% vs [Y]% for existing devices.
4. At a threshold of [X], the rule catches [Y]% of fraud with [Z]% precision.

## Recommendation
[One or two sentences, for example: set the block threshold at X, and send transactions in the Medium risk band to manual review instead of blocking them.]

## Limitations
- The data is likely synthetic, so results may not match real UPI fraud.
- The risk score is a simple hand-written rule set, not a trained machine learning model.
- The dataset covers only a few months, so seasonality cannot be studied.

## How to Open
1. Download `UPI_Fraud.pbix` from this repo.
2. Open it in **Power BI Desktop** (free, Windows).
3. The data is already loaded in the file. To refresh from the source, download the dataset from the link above and point the query to your local file.

## Tools Used
Power BI Desktop, Power Query (M), DAX

## Author
**Sarnendu Chattopadhyay** | https://www.linkedin.com/in/sarnendu-chattopadhyay/
