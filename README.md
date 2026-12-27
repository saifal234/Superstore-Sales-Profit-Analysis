# Superstore Sales & Profit Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project analyzes a retail Superstore dataset (10,800 initial records) to uncover sales trends, category performance, and monthly profitability patterns [0.1.10]. Using Python and interactive Plotly visualizations, raw order data was cleaned, transformed, and analyzed to support data-driven retail decisions [0.1.10].

## 🛠️ Tools & Libraries Used
* **Python** [0.1.10]
* **Pandas & NumPy** (Data cleaning, null handling, datetime conversion, and groupby aggregations) [0.1.10]
* **Plotly Express** (Interactive line charts, bar graphs, pie charts, and sunburst visualizations) [0.1.10]
* **Matplotlib & Seaborn** [0.1.10]

## 🧹 Data Cleaning & Feature Engineering
* **Missing Value Treatment:** Identified and removed 817 incomplete rows (`dropna()`), resulting in a clean dataset of **9,983 valid order records** across 21 features [0.1.10].
* **Date Standardization:** Converted `Order Date` and `Ship Date` columns into proper datetime objects (`pd.to_datetime`) [0.1.10].
* **Feature Extraction:** Extracted `Order_month`, `Order_day`, and `Order_year` from order dates to enable time-based trend analysis [0.1.10].

## 📊 Key Business Insights
* **Top Performing Category:** **Technology** generated the highest revenue (**$834,554**), followed by **Furniture** (**$736,880**) and **Office Supplies** (**$716,838**) [0.1.10].
* **Top Sub-Categories:** **Phones** (**$328,712**) and **Chairs** (**$327,734**) were the leading revenue drivers among all 17 sub-categories [0.1.10].
* **Seasonal Sales & Profit Trends:** Sales peaked during the fourth quarter, with **November** recording the highest monthly sales (**$347,341**) and **December** generating the highest total profit (**$43,302**), followed by **September** (**$36,857**) [0.1.10].

## 📂 Files in This Repository
* `superstore_analysis.ipynb` – Complete Python notebook containing data cleaning, aggregations, and interactive Plotly charts [0.1.10].
