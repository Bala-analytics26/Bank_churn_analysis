# Bank Customer Churn Analysis and Retention Pilot

SQL and Power BI analysis of why bank customers leave, with a recommendation and a test plan.

![Dashboard overview](screenshots/02_overview.png)

## Question
Who is leaving, and how much money is at risk?

## Key result
Customers aged 46 to 60 with only 1 product are 29.75% of all churn (606 of 2,037).
The recommendation is a 6-month pilot offering them a second product.

## Data
Bank customer churn dataset, 10,000 rows, 14 columns.
Source: Kaggle, https://www.kaggle.com/datasets/sidramazam/customer-churn-analysis-dataset

## Files
- [churn_summary.pdf](churn_summary.pdf): one-page summary. Open this first.
- [churn_analysis.sql](churn_analysis.sql): full SQL analysis (data checks, drivers, deep dive).
- [bank_churn_dashboard.pdf](bank_churn_dashboard.pdf): Power BI dashboard, 5 pages, with a what-if slider on the Hotspot page.
- [01_home.png](screenshots/01_home.png)
- [02_overview.png](screenshots/02_overview.png)
- [03_churn_drivers.png](screenshots/03_churn_drivers.png)
- [04_hotspot.png](screenshots/04_hotspot.png)
- [05_info.png](screenshots/05_info.png)
- [bank_churn_dashboard.pbix](bank_churn_dashboard.pbix): Power BI file (open in Power BI Desktop)

## Tools
SQL (PostgreSQL), Power BI