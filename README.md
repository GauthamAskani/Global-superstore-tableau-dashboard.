# 📈 Global Superstore Sales & Profitability Analysis

**Tableau dashboards + SQL Server data warehouse analyzing 4 years (2011–2014) of global retail sales, profit, and shipping performance across 13 regions and 3 product categories.**

📄 **[View the full project report (PDF)](B9IS107_Data_Analaytics_Visualisation_20025842.pdf)** — includes SSIS ETL screenshots, SQL schema, and SSRS reports

📊 [View presentation slides (PPTX)](B9IS107%20-%20Data%20Analytics%20and%20Visualisation%20_%2020025842.pptx)



## 🎯 Project Overview

This project analyzes the Global Superstore dataset (2011–2014) to uncover sales trends, profitability drivers, and regional performance gaps. I designed a star-schema data warehouse in SQL Server, built an SSIS ETL pipeline to load and clean 51,290 raw transaction rows, and created interactive Tableau dashboards and SSRS reports to surface actionable business insights.

**Business questions this project answers:**
- Which regions are actually profitable — and which are losing money?
- Does top-line sales performance guarantee profitability?
- Where does the company's shipping budget actually go?
- What does the sales forecast look like for the next 3 years?

## 💡 Key Insights

- **Central Europe was the single most profitable region**, generating €381,438 in total profit (2011–2014) — more than 3x the second-best region, South (€222,356).
- **Canada was the weakest performer**, with only €10,225 in total profit across the entire 4-year period — a candidate for strategic review.
- **Africa and EMEA ran negative profit margins in every single year from 2011–2014** (Africa as low as -25% to -30% in 2011, improving but still negative by 2014). This isn't a one-off dip — it points to a structural pricing or discounting problem in those markets.
- **Top-selling ≠ most profitable:** the best-selling product of 2011, the Cisco TelePresence System EX90 ($22,638 in sales), actually lost -$1,811 — a clear signal that high-ticket tech items were being over-discounted.
- **Technology is the leading category by sales share (37.53%)**, ahead of Furniture (32.52%) and Office Supplies (29.96%).
- **Strong Q4 seasonality:** December 2011 sales ($333,926) were over 3x January's ($98,898), a pattern that repeated across subsequent years — critical for inventory planning.
- **Shipping cost is driven by volume, not per-order price:** Standard Class shipping made up 45.43% of total shipping spend ($614,631 across 30,775 orders) despite having the lowest average cost per order ($19.97) — the expense comes from order volume, not delivery speed.
- **The sales forecast model projects continued growth**, with November 2017 sales estimated at $899,973, extending the seasonal upward trend seen since 2011.
                   

## 📊 Dashboards

   ### 1. Sales by Region/Country (2011–2014)
   ![Sales by Region Country](01-sales-by-region-country.png)
   Geographic map of global sales concentration. The US alone accounts for $2,627,120 in sales — by far the single largest market in the dataset.

   ### 2. Region Wise Profit Comparison by Year
   ![Region Wise Profit](02-region-wise-profit.png)
    Bar chart of total profit by region, 2011–2014. Central Europe dominates at €381,438; Canada trails at just €10,225.

   ### 3. Category Wise Sales
  ![Category Wise Sales](03-category-wise-sales.png)
    Sales share by category: Technology (37.53%), Furniture (32.52%), Office Supplies (29.96%).

   ### 4. Profit Margin by Region (Year-wise Comparison)
   ![Profit Margin by Region](04-profit-margin-by-region.png)
   Reveals which regions are structurally unprofitable (Africa, EMEA) versus consistently healthy (Caribbean, Central Asia, Southeast Asia).

   ### 5. Sales Forecast Analysis
   ![Sales Forecast](05-sales-forecast.png)
   Time-series forecast projecting sales through 2017, built on 2011–2014 seasonal patterns — supports inventory and sales planning
   ### 6. Combined Dashboard View
   ![Dashboard 1](06-dashboard-1-combined.png)
   Regional profit and sales forecast combined into a single interactive dashboard, filterable by year and region.


   ## 📋 Additional Reports (SSRS)
   Beyond Tableau, I built four SQL Server Reporting Services reports backed by custom stored procedures, demonstrating end-to-end BI delivery — not just dashboard design:

| Report | Key Finding |
|---|---|
| **Sales & Profit by Year/Month** | Confirmed strong Q4 seasonal uplift every year |
| **Shipping Mode Performance** | Standard Class = 45.43% of shipping spend; Same Day has highest per-order cost (€42.94) |
| **Top Products by Year** | Surfaced high-revenue, low/negative-margin products for pricing review |
| **Customer Sales by Area** | Ranked customers by region/state/city to identify key accounts |

## 🏗️ Data Architecture

   Rather than connecting Tableau directly to a flat CSV, I built a proper star-schema warehouse reflecting real-world BI practice:

   - **Fact table:** GlobalSuperStore_Fact — Sales, Profit, Quantity, Discount, Shipping Cost (51,290 source rows)
   - **Dimensions:** Customer_Dim, Date_Dim, Product_Dim, ShipMode_Dim, OrderPriority_Dim
   - **ETL:** Built with SQL Server Integration Services (SSIS) — extraction from Excel, deduplication and cleansing, dimension lookups, and load into SQL Server
                       
   ![Star Schema](Global_SuperStore_Fact_Star_Schema.drawio.svg)
                       
 **Why this matters:** a star schema is the standard pattern used in enterprise BI/analytics teams — this project demonstrates the full pipeline (ETL → warehouse → visualization), not just dashboard design.
                       
---
## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| Data Warehouse | SQL Server |
| ETL | SSIS (SQL Server Integration Services) |
| Visualization | Tableau |
| Reporting | SSRS (SQL Server Reporting Services) |
| Source Data | Kaggle (Excel/CSV) |

---
## 📁 Data Source

  [Global Superstore Dataset — Kaggle](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset)
             

  ## 📂 Repository Structure
  All files are in the repository root (flat structure):
  - README.md
  - 01-sales-by-region-country.png through 06-dashboard-1-combined.png — dashboard screenshots
  - B9IS107_Data_Analaytics_Visualisation_20025842.pdf — full project report
  - B9IS107 - Data Analytics and Visualisation _ 20025842.pptx — presentation slides
  - Global_SuperStore_Fact_Star_Schema.drawio.svg — star schema diagram
  - Global_Superstore2.xlsx — source dataset
  - Dataset Link.txt — link to original Kaggle dataset

                                    
