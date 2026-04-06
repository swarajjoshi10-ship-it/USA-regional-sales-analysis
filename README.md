# 📊 USA Regional Sales Analysis

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Manipulation-150458.svg)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Data_Visualization-4C72B0.svg)](https://seaborn.pydata.org/)

## 📝 Project Overview
This Exploratory Data Analysis (EDA) project dives into **Acme Co.’s 2014–2018 USA sales dataset** (64,000+ records) to identify key revenue and profit drivers across products, channels, and regions. 

The goal of this analysis is to uncover seasonal trends, detect outliers, and align performance against target budgets to optimize pricing, promotions, and market expansion for sustainable growth.

## 🎯 Objectives
* **Identify Drivers:** Pinpoint top-performing products, channels, and regions driving revenue and profit.
* **Trend Analysis:** Uncover seasonal patterns and recurring anomalies for optimized inventory and marketing planning.
* **Risk Mitigation:** Spot pricing and margin risks from outlier transactions.
* **Strategic Growth:** Inform pricing, promotion, and market-expansion strategies.
* **Data Engineering:** Clean and structure a multi-relational dataset to guide the design of an executive **Power BI dashboard**.

## 🛠️ Tech Stack & Methodology
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Techniques Used:**
  * Data Profiling & Cleaning (Handling missing budgets, data type correction, multi-table joins)
  * Univariate & Bivariate Analysis
  * Trend & Seasonality Mapping
  * Outlier Detection (Revenue and Unit Price spectra)
  * Correlation & Customer Segmentation (Revenue vs. Profit Margin)

## 💡 Key Findings & Actionable Insights
1. **Outlier Strategy:** Exclude or formalize bulk-order and promotional SKUs when calculating standard averages to prevent skewed metrics.
2. **Margin Uplift:** Apply top-product pricing levers to mid/low-tier products and reduce costs on underperforming SKUs to lift overall margins.
3. **Export Growth:** High potential for expansion; recommend investing in targeted overseas marketing and stronger distributor partnerships.
4. **Seasonal Planning:** Shift marketing and operational spend toward the historical January trough and May–June peaks. Further investigation is required for a detected anomaly in 2017.
5. **Dashboard Integration:** Successfully engineered and aggregated tables (time series, channel mix, product performance) ready for deployment in Power BI.

## 🚀 How to View
To view the fully executed notebook with all interactive charts and visualizations:

1. Open the [USA Regional Sales Analysis.ipynb](EDA_Regional_Sales_Analysis.ipynb) file in this repository.
2. Alternatively, for the best viewing experience, click the button below to view it interactively in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1nYG7lKSaBgKSlr-k0Cjv0Jrj2rYRgwzH?usp=sharing)

---
*Developed as part of a Data Analytics portfolio.*
