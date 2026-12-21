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
```

---

## Data Source

- **Dataset:** [IBM Telecommunications Industry Sample Data (Kaggle)](https://www.kaggle.com/datasets/avabang/ibm-merged-data)
- **Original Scope:** 7,043 customer records covering demographics, subscribed services, contract details, billing, and churn status.
- **Note:** Raw merged data is stored in `data/raw/df_merged.csv` and the transformed analytical dataset is available in `data/processed/`.

---

## Data Preparation & Notes

- **Source Data (`data/raw/df_merged.csv`):** 7,043 customer records × 34 columns.
- **Processed Data (`data/processed/`):** Enriched to 39 columns with helper fields such as `Tenure Band`, `Tenure Band Sort`, `Churn Flag`, `Did Refund`, `Refund Flag`, `Extra Charge Flag`, and `flag_tenure_revenue_conflict`.
- **Renamed Column:** `Tenure` in the raw CSV is renamed to `Tenure in Months` in the processed Excel file.
- **Null Values:** Missing values exist in `Offer` (3,877 rows) and `Internet Type` (1,526 rows), representing valid business states (no active offer / no internet service) rather than data errors.

---

## Documentation

- **`docs/Telecom_Customer_Churn_Analysis.pptx`:** Executive presentation covering problem framing, insights, limitations, and recommendations.
- **`docs/Dashboard_Measures_Reference.pptx`:** Technical documentation of the DAX measures and calculated columns used in Power BI.

---

## Tools & Technologies

- **Power BI** (Data Modeling, DAX Measures, Field Parameters, Interactive Visuals)
- **Microsoft Excel & Power Query** (Data Cleaning, Feature Engineering, Transformation)
- **PowerPoint** (Executive Storytelling & Technical Documentation)
