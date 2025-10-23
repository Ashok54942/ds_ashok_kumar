Market Sentiment & Trader Behavior Analysis

Made By: Ashok Kumar

📘 Overview

This project explores how trader behavior (profits, trade size, and risk level) changes with market sentiment — whether the market is driven by Fear or Greed.

Using real trading data from Hyperliquid and the Bitcoin Fear & Greed Index, the goal is to find patterns that can help design smarter, emotion-aware trading strategies.

🧩 Objective

Understand the relationship between market sentiment and trading results.

Identify how Fear and Greed affect trade volume, profitability, and risk.

Generate insights that could guide algorithmic or AI-based trading systems.

📊 Datasets Used

Historical Trader Data (Hyperliquid)

Columns: account, coin, execution price, size usd, side, closed pnl, timestamp, etc.

Bitcoin Market Sentiment Dataset

Columns: date, classification (Fear / Greed), value (sentiment score).

Both datasets were cleaned, merged by date, and analyzed together.

🛠️ Folder Structure
ds_ashok/
├── notebook_1.ipynb        # Main Google Colab notebook (all analysis)
├── notebook_2.ipynb        # Optional notebook (if needed)
├── csv_files/              # Contains CSVs and processed data
│   ├── merged_data.csv
│   └── summary_stats.csv
├── outputs/                # Contains generated graphs and visuals
│   ├── pnl_by_sentiment.png
│   ├── trade_volume_trend.png
│   └── correlation_heatmap.png
├── ds_report.pdf           # Final report with insights and visuals
└── README.md               # This file

🚀 Steps to Run the Project

Open Google Colab.

Upload or connect to this folder (ds_ashok/).

Open notebook_1.ipynb.

Run all cells from top to bottom — no code editing required.

The notebook will:

Load both datasets from Google Drive links.

Clean and merge them.

Generate analysis, charts, and summary tables.

Save outputs in /csv_files and /outputs.

📈 Results Summary

During Greed, traders earned higher profits and traded larger volumes.

During Fear, trade sizes and profits dropped as traders became cautious.

Strong correlation found between sentiment score and PnL (Profit & Loss).

Visualizations clearly show behavioral changes based on emotion.

🧠 Key Insights
Market Sentiment	Trader Behavior
Greed	High confidence, bigger trades, higher profits
Fear	Low confidence, smaller trades, cautious approach
📦 Files Generated
File	Description
merged_data.csv	Combined dataset (trades + sentiment)
summary_stats.csv	Summary of metrics by sentiment
pnl_by_sentiment.png	Profit comparison between Fear & Greed
trade_volume_trend.png	Trade volume over time
ds_report.pdf	Final report with findings
🧩 Tools & Libraries Used

Python 3.12

Google Colab / Jupyter Notebook

Pandas, NumPy, Matplotlib, Seaborn

Plotly (optional for interactive graphs)

💡 Conclusion

The analysis shows that emotions drive trading behavior.
When markets are greedy, traders act boldly and gain more; during fear, they trade less and protect capital.
Integrating sentiment data into trading systems can improve decision-making, risk control, and profitability.