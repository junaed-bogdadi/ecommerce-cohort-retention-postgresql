# E-Commerce Customer Cohort & Retention Analysis

![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Metabase](https://img.shields.io/badge/Visualization-Metabase-509EE3?logo=metabase&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Project Overview

This project focuses on analyzing customer retention and repeat purchasing behavior in an e-commerce business using PostgreSQL and Metabase.

The analysis identifies customers who placed orders in November 2025 and tracks their purchasing activity in December 2025 to understand customer retention patterns and potential churn.

The project demonstrates how transactional data can be transformed into actionable business insights through SQL-based analysis and business intelligence dashboards.

---

## Business Objectives

- Identify active customers during November 2025.
- Track returning customers in December 2025.
- Identify customers who have not returned within the observed period.
- Calculate customer retention and non-return rates.
- Identify opportunities for customer re-engagement.
- Present analytical findings through a Metabase dashboard.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| PostgreSQL | Database Management |
| SQL | Data Extraction and Analysis |
| Metabase | Data Visualization and Reporting |
| GitHub | Project Documentation and Portfolio |

---

## Dataset Overview

The project uses a relational e-commerce database consisting of five tables.

| Table Name | Records | Description |
|---|---:|---|
| DimCustomers | 100 | Customer information |
| DimProducts | 41 | Product information |
| FactOrders | 1,200 | Order transactions |
| FactOrderItems | 4,800 | Order-level product details |
| FactPayment | 1,200 | Payment transactions |
| **Total** | **7,341** | **Database records** |

**Transaction Period:** September 14 – December 12, 2025

The primary table used for customer retention analysis is `FactOrders`.

---

## Database Relationships

- DimCustomers → FactOrders
- FactOrders → FactOrderItems
- DimProducts → FactOrderItems
- FactOrders → FactPayment

The database uses primary and foreign keys to establish relationships between customer, product, order, and payment records.

---

## SQL Concepts Applied

- Common Table Expressions (CTEs)
- LEFT JOIN
- GROUP BY
- Date Extraction
- Data Filtering
- Customer Segmentation
- NULL and NOT NULL Conditions
- Primary and Foreign Keys
- Data Aggregation

---

## Analysis Methodology

### Step 1: Identify the Customer Cohort

Extract unique customers who placed orders during November 2025.

### Step 2: Identify December Customers

Extract unique customers who placed orders during December 2025.

### Step 3: Compare Customer Activity

Use a LEFT JOIN to match November customers with December customers based on their customer IDs.

### Step 4: Segment Customers

- Returning customers: Customers observed in both months.
- Non-returning customers: November customers without a recorded December order.

### Step 5: Calculate Retention Metrics

Calculate observed retention and non-return rates using the November customer cohort as the baseline.

---

## Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| November Customer Cohort | 96 |
| Returning Customers | 78 |
| Non-Returning Customers | 18 |
| Customer Retention Rate | 81.25% |
| Customer Non-Return Rate | 18.75% |

### Retention Rate

Retention Rate = (Returning Customers / Total Cohort Customers) × 100

**Retention Rate = 81.25%**

### Non-Return Rate

Non-Return Rate = (Non-Returning Customers / Total Cohort Customers) × 100

**Non-Return Rate = 18.75%**

---

## Metabase Dashboard

The dashboard provides three analytical views:

### Cohort Analysis

Displays all 96 customers from the November cohort and their matching December purchasing activity.

### Churn Customer Analysis

Identifies 18 customers who placed orders in November but had not returned during the available December observation period.

### Returning Customer Analysis

Identifies 78 customers who placed orders in both November and December.

### Dashboard Report

[View Metabase Dashboard (PDF)](./Metabase%20-%20Chohort%20%20Analysis.pdf)

---

## Key Business Insights

- 81.25% of November customers placed another order during the observed December period.
- 78 customers demonstrated repeat purchasing behavior.
- 18 customers represent a potential customer re-engagement opportunity.
- Customer cohort analysis helps businesses monitor changes in repeat purchasing behavior.
- Customer-level segmentation can support more targeted retention strategies.

---

## Business Recommendations

- Monitor customer retention on a monthly basis.
- Develop targeted re-engagement campaigns for non-returning customers.
- Consider loyalty programs to encourage repeat purchases.
- Analyze retention across product categories and customer segments.
- Investigate potential reasons for customer inactivity using additional data.
- Establish consistent customer retention KPIs for ongoing business monitoring.

---

## Analysis Limitations

- December data is available only through December 12, 2025.
- Non-returning customers should not automatically be considered permanently churned customers.
- The analysis uses a monthly active-customer cohort rather than a first-purchase cohort.
- The original queries include order records regardless of their order status, including pending and cancelled orders.
- A complete-month and completed-order analysis would provide a more reliable assessment of actual customer retention.

---

## Project Files

| File | Description |
|---|---|
| [SQL Script](./chohort%20analysis.sql) | Database creation, data insertion and analytical queries |
| [Metabase Dashboard](./Metabase%20-%20Chohort%20%20Analysis.pdf) | Customer retention dashboard and analytical results |

---

## How to Run This Project

1. Create a separate PostgreSQL database.
2. Download the SQL script from this repository.
3. Execute the database creation and data insertion statements.
4. Run the cohort analysis queries individually.
5. Connect PostgreSQL to Metabase.
6. Create the analytical views and dashboard.

**Note:** The SQL script contains DROP TABLE statements. Use a separate project database to avoid unintentionally deleting existing tables.

---

## Future Improvements

- Multi-month cohort retention matrix
- Customer Lifetime Value (CLV) analysis
- RFM customer segmentation
- Product category-wise retention analysis
- Revenue-based customer retention
- Automated monthly retention dashboard

---

## Conclusion

This project demonstrates the practical application of PostgreSQL and Metabase in customer analytics. By analyzing monthly customer activity and repeat purchasing patterns, the project provides a foundation for understanding retention, identifying re-engagement opportunities, and supporting data-driven business decisions.

---

## Author

**Junaed Bogdadi**

Data Analytics | SQL | Business Intelligence

[GitHub Profile](https://github.com/junaed-bogdadi)
