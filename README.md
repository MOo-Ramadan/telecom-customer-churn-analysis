# Telecom Customer Churn Analysis

An end-to-end customer churn analysis built with **Excel**, **Power Query**, and **Power BI (DAX)** on 7,043 telecom customers to diagnose churn drivers, quantify revenue at risk, and deliver actionable retention recommendations.

---

## Project Overview

Customer retention is a primary profitability lever in telecommunications. This project analyzes customer demographics, contract types, services, billing behavior, and tenure to answer:
- **Who** is churning and **how much revenue** is at risk?
- **Which** contract, service, and tenure factors correlate most strongly with churn?
- **Where** should retention teams focus first for maximum impact?

---

## Dashboard Pages

The Power BI report (`powerbi/Telecom_Customer_Churn_Dashboard.pbix`) consists of **4 pages**:

1. **Landing Page** – Clean navigation hub introducing the report structure and sections.
   ![Landing Page](visuals/01_landing_page.png)

2. **Executive Overview** – High-level KPIs (Total Customers, Churned Customers, Churn Rate, Revenue at Risk) and summary trends.
   ![Executive Overview](visuals/02_executive_overview.png)

3. **Churn Drivers** – Deep dive into contract type, tenure bands, internet type, payment method, and service add-ons driving churn.
   ![Churn Drivers](visuals/03_churn_drivers.png)

4. **Segment Explorer** – Interactive breakdown powered by a **Field Parameter** allowing dynamic slicing across customer dimensions.
   ![Segment Explorer](visuals/04_segment_explorer.png)

---

## Repository Structure

```text
telecom-customer-churn-analysis/
├── data/
│   ├── raw/
│   │   └── df_merged.csv
│   └── processed/
│       └── IBM - Telecommunications Industry Sample Data.xlsx
├── powerbi/
│   └── Telecom_Customer_Churn_Dashboard.pbix
├── docs/
│   ├── Telecom_Customer_Churn_Analysis.pptx
│   └── Dashboard_Measures_Reference.pptx
└── visuals/
    ├── 01_landing_page.png
    ├── 02_executive_overview.png
    ├── 03_churn_drivers.png
    └── 04_segment_explorer.png
