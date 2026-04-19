# 📊 Financial KPI Monitoring & Profitability Dashboard

## 🚀 Overview
This project presents a **Power BI Financial Dashboard** designed to monitor key business KPIs such as revenue, cost, profit, and budget performance. It enables stakeholders to track financial health, identify trends, and make data-driven decisions efficiently.

---

## 🎯 Objective
To build an interactive dashboard that provides a clear view of:
- Revenue & Cost analysis  
- Profitability tracking  
- Budget vs Actual comparison  
- Performance across regions, products, and sales channels  

---

## 🛠️ Tools & Technologies
- Power BI (Data Visualization & Dashboarding)  
- Microsoft Excel (Dataset)  
- DAX (Data Analysis Expressions)  
- Power Query (Data Cleaning & Transformation)  

---

## 📁 Dataset Description
The dataset contains 100+ rows of simulated business data with the following fields:
- Date, Month, Quarter, Year  
- Region, Department  
- Product Category, Product Name  
- Revenue, Cost of Goods Sold, Operating Expenses  
- Gross Profit, Net Profit, Profit Margin %  
- Budgeted Revenue, Actual Revenue, Budget Variance  
- Customer Segment, Sales Channel  

---

## ⚙️ Data Preparation (Power Query)
- Removed null values and duplicates  
- Standardized data types (Date, Currency, Percentage)  
- Created time-based columns (Month, Quarter, Year)  
- Renamed columns for clarity  
- Applied formatting for financial fields  


## 📊 Key DAX Measures
```DAX
Total Revenue = SUM(Data[Revenue])

Total Cost = SUM(Data[Cost of Goods Sold]) + SUM(Data[Operating Expenses])

Gross Profit = [Total Revenue] - SUM(Data[Cost of Goods Sold])

Net Profit = [Total Revenue] - [Total Cost]

Profit Margin % = DIVIDE([Net Profit], [Total Revenue], 0) * 100

Budget Variance = SUM(Data[Actual Revenue]) - SUM(Data[Budgeted Revenue])

Revenue Growth % =
DIVIDE(
    [Total Revenue] - CALCULATE([Total Revenue], DATEADD(Data[Date], -1, YEAR)),
    CALCULATE([Total Revenue], DATEADD(Data[Date], -1, YEAR))
) * 100
financial-kpi-dashboard- <a href = "https://github.com/shlaghit7/Financial-KPI-Profitability-Dashboard/tree/main"
│── Financial_KPI_Dataset.xlsx- <a href="https://github.com/shlaghit7/Financial-KPI-Profitability-Dashboard/blob/main/Financial_KPI_Dataset.xlsx"
│── Financial_Dashboard.pbix<img width="1536" height="1024" alt="Financial KPI Dashboard Apr 19, 2026, 03_58_41 PM" src="https://github.com/user-attachments/assets/0b60fb6b-9de3-4c06-9498-add514fc1227" />

│── dashboard_preview.png <img width="1920" height="1080" alt="Screenshot (60)" src="https://github.com/user-attachments/assets/c922f5eb-889a-4d9d-a637-370786e16bf7" />

│── README.md
