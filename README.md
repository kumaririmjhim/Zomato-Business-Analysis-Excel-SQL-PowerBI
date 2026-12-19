# Zomato-Business-Analysis-Excel-SQL-PowerBI
End-to-end Business Analyst case study on Zomato (~7,105 restaurants):  Data Cleaning (Excel), SQL Analysis (PostgreSQL), and KPI Dashboarding (Power BI).
# Zomato Restaurant Expansion & Performance — Business Analysis Case Study

## 1. Business Problem
A food-delivery aggregator and restaurant strategy team wants to understand local market density, pricing tiers, online ordering adoption, and rating gaps across ~7,105 Zomato-listed restaurants. The goal is to help stakeholders make data-backed decisions on **where to expand**, **how to price**, and **which segments need online ordering or table-booking focus**.




## 3. Data & Technical Execution
- **Excel (Data Preparation):** Cleaned ~7,105 rows, imputed missing `avg_cost_two` values using the median, preserved `rating` NULLs to prevent skewed averages, and engineered business features (`rating_status`, `cost_category`, `cuisines_count`).
- **PostgreSQL (Analysis):** Imported cleaned data and executed SQL queries (`GROUP BY`, `CASE WHEN`, `DENSE_RANK`) to evaluate area-wise saturation, cost vs. rating, and online order trends.
- **Power BI (KPI Dashboarding):** Built an interactive executive dashboard with 4 KPIs, dynamic slicers (`online_order`, `table_booking`, `cost_category`), and 4 core visuals.

## 4. Dashboard Preview
![Zomato Power BI Dashboard](https://github.com/kumaririmjhim/Zomato-Business-Analysis-Excel-SQL-PowerBI/blob/main/Screenshot%20(237).png?raw=true)
![Zomato Power BI Dashboard](https://github.com/kumaririmjhim/Zomato-Business-Analysis-Excel-SQL-PowerBI/blob/main/Screenshot%20(232).png?raw=true)
![Zomato Power BI Dashboard](https://github.com/kumaririmjhim/Zomato-Business-Analysis-Excel-SQL-PowerBI/blob/main/Screenshot%20(233).png?raw=true)
![Zomato Power BI Dashboard](https://github.com/kumaririmjhim/Zomato-Business-Analysis-Excel-SQL-PowerBI/blob/main/Screenshot%20(234).png?raw=true)
![Zomato Power BI Dashboard](https://github.com/kumaririmjhim/Zomato-Business-Analysis-Excel-SQL-PowerBI/blob/main/Screenshot%20(235).png?raw=true)
![Zomato Power BI Dashboard](https://github.com/kumaririmjhim/Zomato-Business-Analysis-Excel-SQL-PowerBI/blob/main/Screenshot%20(236).png?raw=true)










## 5. Key Business Recommendations
- **Target High-Demand, Low-Saturation Areas:** Prioritize marketing and partner onboarding in top-performing areas while exploring mid-tier areas with lower competition.
- **Drive Online Ordering Adoption:** Push offline-only restaurants in Budget and Mid-Range cost categories to enable online delivery to capture higher order volume.
- **Focus on Rating Coverage:** Run customer feedback campaigns for `Not Rated` listings to improve platform trust and conversion rates.

## 6. Repository Contents
- `zomato_cleaned.csv` — Cleaned dataset used for analysis
- `zomato_analysis.sql` — PostgreSQL business queries
- `zomato_dashboard.pbix` — Interactive Power BI report
- `dashboard_screenshot.png` — Visual dashboard preview
