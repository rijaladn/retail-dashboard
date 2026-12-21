# Retail Sales Performance Dashboard (2023)

## 1. Project Overview

This project analyzes full-year **2023** retail sales performance using **Microsoft Excel** (`excel/dashboard_retail.xlsx`) and **Power BI** (`powerbi/retail_dashboard.pbix`). It tracks key revenue KPIs, monthly sales trends, product category performance, and customer demographics to support data-driven business decisions.

From the original dataset of 1,000 rows, **998 transactions from 2023** were analyzed, generating a total revenue of **454,470**, with **2,510 units sold** and an Average Order Value (AOV) of **455.38** (displayed as **455** on the KPI card).

## 2. Dashboard Preview

![Power BI Dashboard](assets/powerbi_dashboard.png)

## 3. Dataset

The dataset contains retail transaction records with the following columns:

| Column | Description |
| :--- | :--- |
| Transaction ID | Unique transaction identifier |
| Date | Transaction date |
| Customer ID | Customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Product Category | Purchased product category |
| Quantity | Number of items purchased |
| Price per Unit | Price per item |
| Total Amount | Total transaction value |

- **Analysis Scope:** January–December 2023 (**998 transactions**). Two records dated January 1, 2024 were excluded using a `Year = 2023` filter to ensure consistent annual and monthly comparisons.
- **Dataset Source:** [Retail Sales Dataset on Kaggle](https://www.kaggle.com/datasets/terencekatua/retail-sales-dataset)
- **Dataset File:** `dataset/retail_sales_dataset.csv`

## 4. Tools & Technologies

- **Microsoft Excel** (`excel/dashboard_retail.xlsx`) – Data exploration, PivotTables, and preliminary validation.
- **Microsoft Power BI Desktop** (`powerbi/retail_dashboard.pbix`) – Interactive dashboard development and dark-mode visual design.
- **Power Query Editor** – Data cleaning, transformation, and conditional column creation.
- **DAX (Data Analysis Expressions)** – Custom KPI and analytical measure calculations.
- **Data Modeling** – Star Schema relationship between fact and dimension tables.

## 5. Data Cleaning

Data preparation and validation were performed using Microsoft Excel and Power Query. The main activities included:

- Verified data types and column formatting consistency.
- Checked for missing values and duplicate transaction IDs (**0 missing values** and **0 duplicates** found).
- Validated transaction totals using a `Check Amount` column.
- Created customer age segments (`18-24`, `25-34`, `35-44`, `45-54`, and `55+`) using an `Age Group` conditional column.
- Applied a `Year = 2023` filter to isolate the full-year reporting period.

## 6. Analysis & Dashboard

The Power BI dashboard (`powerbi/retail_dashboard.pbix`) delivers an executive single-page view built on a **Star Schema** data model, consisting of the `RetailSales` fact table linked to the `DimDate` dimension table.

### Key Performance Indicators (KPIs)
- Total Revenue (`454,470`)
- Total Transactions (`998`)
- Total Quantity Sold (`2,510`)
- Average Order Value (`455.38`, displayed as `455`)

### Visualizations
- **Monthly Revenue Trend** (Area Chart)
- **Revenue by Product Category** (Bar Chart)
- **Total Revenue & AOV by Age Group** (Combo Chart)
- **Total Revenue by Gender** (Donut Chart)

### Interactive Features
- Dropdown slicers for **Product Category** and **Gender**.
- Dynamic DAX KPI calculations and cross-filtering across all visuals.
- Dark-mode UI (`#0F172A` canvas and `#1E293B` cards) for readability.

## 7. Key Insights

Based on the 2023 retail sales analysis:

- **Overall Performance:** Total revenue reached **454,470** from **998 transactions**, with **2,510 items sold** and an AOV of **455.38**.
- **Monthly Trends:** Revenue peaked in **May (`53,150`)**, followed by **October (`46,580`)** and **December (`44,690`)**. The lowest revenue occurred in **September (`23,620`)**, followed by **March (`28,990`)**.
- **Product Category:** **Electronics** generated the highest revenue at **156,875 (`34.52%`)**, followed by **Clothing** at **155,580 (`34.23%`)** and **Beauty** at **142,015 (`31.25%`)**. Clothing recorded the highest sales volume at **894 units**, while Beauty had the highest AOV at **464.10**.
- **Gender:** **Female** customers contributed **232,840 (`51.23%`)**, slightly ahead of **Male** customers at **221,630 (`48.77%`)**.
- **Age Group:** The **45–54** segment generated the highest total revenue (**97,235 / `21.40%`**), closely followed by **25–34** (**97,090 / `21.36%`**). AOV peaked in the **18–24** segment (**501.01**) and declined across older age groups, reaching **419.35** in the **55+** segment.

## 8. Conclusion & Recommendations

This project demonstrates how Microsoft Excel and Power BI can transform raw retail transaction data into meaningful business insights. Based on the 2023 findings, the following recommendations can be considered:

1. **Improve sales during low-performing months:** Consider targeted promotions and marketing campaigns in **March** and **September** to improve monthly revenue.
2. **Develop age-based marketing strategies:** Consider tailored promotions for the **18–24** segment, which recorded the highest AOV, and the **45–54** segment, which generated the highest revenue.
3. **Increase Beauty category sales volume:** Apply cross-selling and product bundling strategies to increase unit sales while maintaining the category's relatively high AOV (**464.10**).

Overall, this project demonstrates the application of data cleaning, exploratory analysis, KPI calculations, data modeling, and interactive visualization to support retail sales performance evaluation.