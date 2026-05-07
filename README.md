# Pharmacy Sales Analytics Dashboard | Power BI

## Overview

This Power BI project analyzes pharmacy sales performance across multiple European countries using transactional sales data. The dashboard was designed to provide business insights into revenue trends, profitability, product performance, promotional effectiveness, and regional sales distribution.

The project demonstrates end-to-end business intelligence workflow including:

- Data modeling using a star schema
- Data transformation with Power Query
- DAX calculations and time intelligence
- Interactive dashboard development
- Business KPI analysis
- Data visualization and storytelling

---

# Business Problem

Pharmacy retailers need visibility into:

- Revenue and profitability trends
- Best-performing product categories
- Promotion effectiveness
- Regional sales performance
- Pharmacy-level performance metrics

This dashboard helps decision-makers monitor business performance and identify opportunities for operational and marketing improvements.

---

# Dataset Information

The dataset contains:

- 62,000+ sales transactions
- 220 products
- 120 pharmacies
- 2 years of sales history

## Tables Used

### Fact Table
- FactSales

### Dimension Tables
- DimDate
- DimProduct
- DimPharmacy

---

# Data Model

The project follows a **star schema** design for optimized reporting performance and scalability.

## Relationships

| From Table | Column | To Table | Column |
|---|---|---|---|
| FactSales | DateKey | DimDate | DateKey |
| FactSales | ProductID | DimProduct | ProductID |
| FactSales | PharmacyID | DimPharmacy | PharmacyID |

## Data Model Screenshot

![Data Model](screenshots/data-model.png)

---

# Dashboard Pages

## 1. Executive Overview

The Executive Overview page provides a high-level summary of business performance.

### KPIs Included
- Total Revenue
- Total Margin
- Gross Margin %
- Units Sold
- Revenue YoY %

### Visuals Included
- Monthly Revenue Trend
- Revenue by Product Category
- Revenue by Country
- Top Products Table
- Interactive Filters

### Screenshot

![Executive Overview](screenshots/executive-overview.png)

---

## 2. Promotion Analytics

This page analyzes the impact of promotions on revenue and profitability.

### Metrics Included
- Promo Revenue
- Non-Promo Revenue
- Promo Revenue %
- Promo Margin %
- Promo Units Sold

### Analysis Included
- Promo vs Non-Promo Trends
- Promotion Performance by Category
- Regional Promotion Analysis
- Product-Level Promotion Performance

### Screenshot

![Promotion Analytics](screenshots/promotion-analytics.png)

---

# DAX Measures

The project includes several business and time intelligence measures.

## Sample Measures

### Total Revenue

```DAX
Total Revenue =
SUM(FactSales[RevenueEUR])
```

### Gross Margin %

```DAX
Gross Margin % =
DIVIDE(
    [Total Margin],
    [Total Revenue]
)
```

### Revenue YoY %

```DAX
Revenue YoY % =
VAR CurrentRevenue =
    [Total Revenue]

VAR PreviousRevenue =
    [Revenue PY]

RETURN
IF(
    NOT ISBLANK(PreviousRevenue),
    DIVIDE(CurrentRevenue - PreviousRevenue, PreviousRevenue)
)
```

---

# Key Business Insights

- Prescription products generated the highest revenue contribution.
- Promotional campaigns increased unit sales significantly across OTC categories.
- Germany and France showed the strongest regional sales performance.
- Gross margins remained stable despite promotional discounts.
- Wellness and Personal Care products demonstrated consistent profitability growth.

---

# Tools & Technologies Used

- Power BI
- Power Query
- DAX
- Data Modeling
- Excel / CSV
- Interactive Data Visualization

---

# Features Implemented

- Star Schema Data Model
- Time Intelligence Calculations
- Dynamic Filtering
- KPI Cards
- Geographic Analysis
- Interactive Slicers
- Promotion Performance Analysis
- Business Trend Analysis

---



Karthikeyan
Aspiring Data Analytics

Data Analytics & Power BI Portfolio Project

Built to demonstrate:
- Data Analytics
- Business Intelligence
- DAX
- Dashboard Design
- Data Storytelling
