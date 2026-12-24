# 📊 Amazon Sales Performance Dashboard (Excel)

An interactive Microsoft Excel dashboard built to analyze 2025 Amazon sales data across product categories, customer segments, locations, and payment methods.

![Amazon Sales Performance Dashboard](dashboard-preview.png)

## 🎯 Project Overview
This project transforms raw order records (`amazon_sales_data_2025`) into an executive-ready reporting tool. Users can dynamically filter revenue, order volume, and cancellation trends without touching the underlying data.

## 📈 Key Metrics & KPIs
* **Total Revenue:** $243,845
* **Total Units Sold:** 714
* **Total Orders:** 250
* **Average Order Value (AOV):** $975.38
* **Cancellation Rate:** 30.80%

## 🔍 Key Business Insights
* **Top-Performing Categories:** Electronics ($129,950) and Home Appliances ($105,000) drive over 95% of total revenue.
* **Best-Selling Products:** Refrigerators ($78,000) and Laptops ($55,000) lead individual product sales.
* **Order Status Split:** Orders are nearly evenly distributed across Pending (35%), Completed (34%), and Cancelled (31%), highlighting an opportunity to reduce cancellations.
* **Payment Preferences:** PayPal (26%) and Debit Card (22%) are the most frequently used payment methods.

## 🛠️ Excel Tools & Techniques Used
* **Data Modeling:** Structured Excel Tables & multi-sheet architecture (`Data`, `PivotTable`, `KPIs`, `Dashboard`)
* **Analysis:** PivotTables & PivotCharts for dynamic aggregation
* **Interactivity:** Connected Slicers (*Status*, *Category*, *Customer Location*, *Payment Method*)
* **Design:** Custom KPI cards, percentage/currency formatting, and clean visual hierarchy

## 🚀 How to Use
1. Download the `.xlsx` file from this repository.
2. Open it in **Microsoft Excel** (Desktop version recommended for full slicer support).
3. Click any button inside the **Status**, **Category**, **Customer Location**, or **Payment Method** slicers to filter all KPIs and charts simultaneously.
