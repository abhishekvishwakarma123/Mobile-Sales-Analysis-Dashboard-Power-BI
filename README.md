
# 📱 Mobile Sales Analysis Dashboard | Power BI

## 📌 Project Overview

The **Mobile Sales Analysis Dashboard** is an interactive Business Intelligence project developed using Microsoft Power BI and Microsoft Excel.

The project focuses on analyzing mobile sales data to understand revenue performance, product demand, customer purchasing behavior, geographical sales distribution, payment preferences, and customer satisfaction.

The dashboard transforms raw sales transaction data into meaningful visual insights, enabling businesses to monitor key performance indicators (KPIs), identify sales trends, evaluate product performance, and support data-driven business decisions.

## 🎯 Business Problem Statement

Mobile retail businesses generate large volumes of sales data across multiple brands, products, cities, and payment methods.

However, analyzing this information through raw Excel records or manually prepared reports can make it difficult to:

- Monitor overall sales and transaction performance.
- Identify top-performing mobile brands and models.
- Understand city-wise sales contributions.
- Analyze customer payment preferences.
- Monitor customer satisfaction through ratings.
- Track monthly sales and quantity trends.
- Compare business performance across different periods.

**Business Objective:** To develop a centralized and interactive Power BI dashboard that simplifies mobile sales reporting and provides actionable business insights for better sales performance monitoring and decision-making.

## 💡 Business Solution

To solve these reporting and analysis challenges, I developed an interactive Power BI dashboard with multiple visualizations, KPI indicators, and dynamic filters.

The dashboard provides:

1. Centralized sales performance monitoring.
2. Brand-wise and model-wise revenue analysis.
3. City-wise geographical sales analysis.
4. Monthly quantity trend monitoring.
5. Customer rating and satisfaction analysis.
6. Payment method distribution analysis.
7. Interactive reporting through slicers and filters.
8. Month-to-date and same-period-last-year reporting options.

## 📊 Dataset Information

The project uses a mobile sales transaction dataset containing:

| Dataset Attribute | Details |
|---|---|
| Total Records | 3,835 |
| Total Columns | 14 |
| Time Period | 2021–2024 |
| Mobile Brands | 5 |
| Mobile Models | 15 |
| Cities | 19 |
| Payment Methods | 4 |

### Dataset Columns

- Transaction ID
- Day
- Month
- Year
- Day Name
- Brand
- Units Sold
- Price Per Unit
- Customer Name
- Customer Age
- City
- Payment Method
- Customer Ratings
- Mobile Model

## 📈 Dashboard Features

### 1. Sales Performance KPIs
- Total Sales
- Total Quantity Sold
- Total Transactions
- Brand-wise Sales Performance

### 2. Geographical Sales Analysis
- City-wise Sales Distribution.
- Interactive map visualization.
- Identification of high-performing sales locations.

### 3. Monthly Sales Analysis
- Month-wise Quantity Sold.
- Monthly sales performance trends.
- Identification of changes in product demand.

### 4. Customer Rating Analysis
- Customer ratings distribution.
- Good, Average, and Poor rating categories.
- Customer satisfaction monitoring.

### 5. Payment Method Analysis
- Cash Transactions.
- Credit Card Transactions.
- Debit Card Transactions.
- UPI Transactions.

### 6. Mobile Brand & Model Analysis
- Total Sales by Mobile Brand.
- Total Sales by Mobile Model.
- Comparison of product performance.
- Identification of high-revenue models.

### 7. Interactive Dashboard Filters
- Mobile Model Slicer.
- Payment Method Slicer.
- Brand Slicer.
- Month Selection.
- Month-to-Date (MTD) Report.
- Same Period Last Year.

## 🔍 Key Business Insights

Based on the complete dataset:

- Total sales value is approximately 769.20 million.
- Total transactions: 3,835.
- Total units sold: 19,150.
- Apple recorded the highest total sales value among the five brands.
- Delhi recorded the highest city-wise sales value.
- UPI was the most frequently used payment method.
- 5-star ratings were the most common customer rating.

### Example: Mobile Model Analysis

When the Galaxy S21 filter is selected:

- Sales Value: 53.27 Million
- Total Transactions: 260
- Units Sold: 1,305
- Brand: Samsung

This demonstrates how interactive filtering helps analyze the performance of individual mobile models.

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboard development |
| Microsoft Excel | Dataset management and analysis |
| Power Query | Data transformation and preparation |
| DAX | KPI calculations and analytical measures |
| Data Visualization | Business insights and reporting |

## 🧮 Key Business Metrics

**Total Sales**

Total Sales = Units Sold × Price Per Unit

**Total Quantity**

Total Quantity = SUM(Units Sold)

**Total Transactions**

Total Transactions = DISTINCTCOUNT(Transaction ID)

**Average Transaction Value**

Average Transaction Value = Total Sales / Total Transactions

## 📂 Project Folder Structure

```text
Mobile-Sales-Analysis-Dashboard/
│
├── Dataset/
│   └── Mobile-Sales-Data.xlsx
│
├── Dashboard/
│   └── Mobile-Sales-Dashboard.pbix
│
├── Screenshots/
│   └── Mobile-Sales-Dashboard.png
│
└── README.md
```

## 🚀 Business Impact

This dashboard provides a structured approach to mobile sales performance monitoring.

It helps business users:

- Understand sales and revenue performance.
- Identify high-performing brands and mobile models.
- Monitor geographical sales distribution.
- Understand customer payment behavior.
- Track customer satisfaction indicators.
- Monitor monthly product demand.
- Reduce dependence on manually prepared reports.

**Overall Outcome:** Developed an interactive Business Intelligence solution that converts raw mobile sales records into an organized sales reporting and analysis dashboard.

⭐ If you find this project useful, feel free to explore the repository and share your feedback!

## 📸 Dashboard Screenshots & Demo

Explore the different views of the Mobile Sales Analysis Dashboard.

| Dashboard View | Screenshot |
|---|---|
| **1. Main Dashboard** | [View Dashboard Screenshot](https://github.com/abhishekvishwakarma123/Mobile-Sales-Analysis-Dashboard-Power-BI/blob/main/Snapshot%20of%20the%20Dashboard.png) |
| **2. MTD Report (Month-to-Date)** | [View MTD Report](Screenshots/mtd-report.png) |
| **3. Same Period Last Year** | [View Previous Year Report](Screenshots/same-period-last-year.png) |





## 📸 Dashboard Screenshots & Demo

### 1. Main Dashboard
![Main Dashboard](Screenshots/dashboard.png)

[🔗 View Full Dashboard Screenshot](https://github.com/abhishekvishwakarma123/Mobile-Sales-Analysis-Dashboard-Power-BI/blob/main/Snapshot%20of%20the%20Dashboard.png)

### 2. MTD Report (Month-to-Date)
![MTD Report](Screenshots/mtd-report.png)

[🔗 View Full MTD Report](Screenshots/mtd-report.png)

### 3. Same Period Last Year
![Same Period Last Year](Screenshots/same-period-last-year.png)

[🔗 View Full Previous Year Report](Screenshots/same-period-last-year.png)
