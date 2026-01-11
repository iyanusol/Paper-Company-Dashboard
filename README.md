# 📊 Paper Company Sales Dashboard (Power BI)

## Project Overview
This project delivers an end-to-end **Business Intelligence Sales Dashboard** built for a fictional paper products company.  
The objective was to transform raw transactional data into a **decision-ready Power BI dashboard** that balances usability, analytical depth, and visual clarity.

![Dashboard Page 1](images/Dashboard%20Page%201.png)

The dashboard enables stakeholders to:
- Track overall sales, profit, and order performance
- Understand category and regional contributions
- Identify product-level profit drivers
- Analyze monthly sales and profit trends
- Drill through from high-level KPIs to detailed product insights

---

## 🔍 Project Workflow

###  Dataset Selection (Kaggle)
The project began with selecting a **retail / office supplies dataset from Kaggle**, chosen for its:
- Multi-table structure (orders, products, pricing)
- Time-based fields (year, quarter, month)
- Rich categorical dimensions (category, region, segment, product)

This made the dataset suitable for **real-world BI modeling and storytelling**, rather than simple chart creation.

---

### Data Cleaning & Preparation (Excel)
Before loading the data into Power BI, all datasets were cleaned and standardized in **Microsoft Excel** to ensure data accuracy and consistency.

Key cleaning steps:
- Removed duplicates and invalid records
- Standardized category and product naming
- Corrected numeric data types
- Created clean date components for analysis
- Handled missing and malformed values

**Sample Excel formulas used during cleaning:**
```excel
=TRIM(A2)
=PROPER(A2)
=IFERROR(VALUE(B2),0)
=LEFT(TEXT(C2,"mmmm"),3)
=TEXT(D2,"yyyy")
```
These formulas helped normalize text fields, prevent calculation errors, and prepare date values for time-series analysis.

Excel cleaning snapshots:
![Cleaned Excel – Step 1](images/cleaned_excel_3.png)

![Cleaned Excel – Step 2](images/cleaned_excel_4.png)

###  Data Modeling (Power BI)

A clean relational data model was built in Power BI using a star-schema approach:

Order_Details as the primary fact table

Supporting dimension tables for Orders, Products, and Pricing

One-to-many relationships to ensure correct filter propagation

This structure supports:

- Accurate aggregations
- Reliable slicer behavior
- Scalable analysis

Data model view:
![Data Model Relationships](images/relationships.png)


### DAX Measures & Calculated Columns

Custom DAX measures and calculated columns were created to drive KPIs, trends, and profitability analysis.

Core Measures:

```
Total Sales = SUM('Order_Details'[Sales])

Total Profit = SUM('Order_Details'[Profit_After_Expenses])

Total Orders = DISTINCTCOUNT('Orders'[Order_ID])

Average Order Value =
DIVIDE([Total Sales], [Total Orders])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales])

```

** Calculated Columns (for readability & sorting): **

```
Order_Month_Abbrev = LEFT('Orders'[Order_Month_Name], 3)

```

These calculations power:

KPI cards

- Time-series analysis
- Category and regional comparisons
- Correct month ordering in visuals


### Visual Design & UI Planning (Adobe Illustrator)

Before dashboard construction, the layout and visual theme were designed in Adobe Illustrator.

** Design goals:** 

Neutral, professional tone

Clean spacing and hierarchy

High data density without visual overload

Clear executive-level readability

![Building Visuals](images/building%20visuals.png)

** Color palette (green tones to represent growth & stability): ** 

```
#0D7A3B – Primary deep green

#2FAE60 – Accent green

#E6F4EA – Soft background green

#F7F9F7 – Neutral canvas
```

![Dashboard Creation](images/dashboard%20creation.png)

Custom icons and layout elements were created externally and imported into Power BI to ensure visual consistency and reduce default visual clutter.
Design & build process:

### Dashboard Development (Power BI)

** Page 1 – Sales Overview **

This page provides a high-level performance snapshot:

KPI summary (Sales, Profit, Orders, AOV, Quantity)

- Total Sales by Category
- Region by Profit Margin
- Sales Distribution by Category
- Monthly Sales & Profit trends
- Product Margin vs Volume analysis

![Dashboard Page 1](images/Dashboard%20Page%201.png)

** Page 2 – Performance Review & Product Breakdown **
Focused on deeper analysis:

- Regional performance summary table
- Product-level breakdown
- Decomposition Tree for profit drivers by category, product, and region

![Dashboard Page 2](images/Dashboard%20Page%202.png)


### Drill-Through Analysis
Dedicated drill-through pages allow users to explore detailed product and regional insights without cluttering the main dashboard.

![Drillthrough Page 1](images/Dashboard%20Drillthrough%201.png)

![Drillthrough Page 2](images/Dashboard%20Drillthrough%202.png)

** Key Insights **

- Sales are primarily driven by the Printing & Technology category
- Profit margins remain relatively balanced across regions
- Clear seasonal patterns appear in monthly sales performance
- Profit optimization opportunities are strongest at the product level, rather than through regional expansion


## 🔗 Connect With Me

GitHub: https://github.com/iyanusol
LinkedIn: https://www.linkedin.com/in/iyanu-adebara-5a62a0103/
