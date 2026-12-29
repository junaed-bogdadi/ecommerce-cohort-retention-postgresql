
# E-Commerce Customer Cohort & Retention Analysis

### PostgreSQL | Customer Analytics | Metabase | Business Intelligence

![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Metabase](https://img.shields.io/badge/Visualization-Metabase-509EE3?logo=metabase&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Analytics](https://img.shields.io/badge/Domain-Customer%20Analytics-00897B)

---

> Transforming transactional data into actionable customer
> retention and repeat purchasing insights.

---

## Executive Summary

This project demonstrates customer cohort analysis using
PostgreSQL and Metabase to evaluate customer activity,
repeat ordering behaviour, and potential re-engagement
opportunities within an e-commerce business.

The analysis identifies customers with recorded orders
during November 2025 and evaluates their subsequent order
activity between December 1 and December 12, 2025.

Two analytical perspectives are presented:

- All-order-status analysis, consistent with the original
  Metabase dashboard.
- Completed-order analysis, providing a more restricted
  measure of observed repeat purchasing behaviour.

This distinction improves KPI transparency and demonstrates
the importance of business logic in customer analytics.

---

## Project at a Glance

| Attribute | Description |
|---|---|
| Analytical Domain | E-Commerce Customer Analytics |
| Database | PostgreSQL |
| Visualization | Metabase |
| Transaction Records | 1,200 Orders |
| Registered Customers | 100 |
| Products | 41 |
| Total Database Records | 7,341 |
| Dataset Period | September 14 – December 12, 2025 |
| Baseline Cohort | November 2025 |
| Observation Period | December 1–12, 2025 |
| Analysis Type | Active-Customer Cohort Analysis |

---

## Key Analytical Results

| Metric | All Order Statuses | Completed Orders Only |
|---|---:|---:|
| November Customer Cohort | 96 | 91 |
| Returning Customers | 78 | 57 |
| Non-Returning Customers | 18 | 34 |
| Observed Repeat Order Rate | 81.25% | 62.64% |
| Observed Non-Return Rate | 18.75% | 37.36% |

> The original dashboard uses all recorded order statuses.
> The completed-order results were independently recalculated
> from the 1,200 order records included in the SQL script.
>
> Both results represent a partial December observation
> period and should not be interpreted as full-month
> customer retention rates.

---

## Business Objectives

- Identify active customers during the baseline period.
- Measure subsequent customer order activity.
- Distinguish completed purchases from pending and cancelled
  order activity.
- Calculate observed repeat order and non-return rates.
- Identify potential customer re-engagement opportunities.
- Establish reliable and transparent KPI definitions.
- Demonstrate SQL-based business analytics and reporting.

---

## Database Overview

| Table | Records | Description |
|---|---:|---|
| DimCustomers | 100 | Customer information |
| DimProducts | 41 | Product information |
| FactOrders | 1,200 | Order-level transactions |
| FactOrderItems | 4,800 | Order-level product details |
| FactPayment | 1,200 | Payment transactions |
| Total | 7,341 | Combined database records |

The primary table used for cohort analysis is `FactOrders`.

### Database Relationships

```mermaid
erDiagram
    DimCustomers ||--o{ FactOrders : places
    FactOrders ||--o{ FactOrderItems : contains
    DimProducts ||--o{ FactOrderItems : includes
    FactOrders ||--o{ FactPayment : associated_with
```

The database uses relational keys to connect customer,
order, product, and payment information.

---

## Order Status Distribution

The source dataset contains the following order statuses:

| Order Status | Orders | Share |
|---|---:|---:|
| Completed | 713 | 59.42% |
| Cancelled | 246 | 20.50% |
| Pending | 241 | 20.08% |
| Total | 1,200 | 100% |

This distribution demonstrates why order status must be
considered when defining customer purchase-related KPIs.

A recorded order does not necessarily represent a
successfully completed purchase.

---

## Analytical Methodology

```mermaid
flowchart TD
    A[Transactional Database] --> B[Data Validation]
    B --> C[Define November Customer Cohort]
    C --> D[Identify December 1-12 Customers]
    D --> E[Match Distinct Customer IDs]
    E --> F[Returning Customers]
    E --> G[Non-Returning Customers]
    F --> H[Calculate Observed Repeat Order Rate]
    G --> I[Calculate Observed Non-Return Rate]
    H --> J[Business Insights]
    I --> J
```

### Step 1 — Define the Baseline Cohort

Identify distinct customers with qualifying orders
between November 1 and November 30, 2025.

### Step 2 — Define the Observation Period

Identify qualifying customer orders between
December 1 and December 12, 2025.

### Step 3 — Match Customer Activity

Use a LEFT JOIN to compare the baseline cohort with
customers observed during the subsequent period.

### Step 4 — Classify Customers

- Returning: Customers with qualifying order activity
  in both periods.
- Non-returning: Baseline customers with no qualifying
  order during the observed December period.

### Step 5 — Calculate KPIs

Calculate the customer-level repeat order rate and
non-return rate using the baseline cohort as the denominator.

---

## KPI Definitions

### Observed Repeat Order Rate

```
Returning Customers / Baseline Cohort Customers × 100
```

### Observed Non-Return Rate

```
Non-Returning Customers / Baseline Cohort Customers × 100
```

### Completed-Order Definition

An order qualifies for the completed-order analysis
when its status equals `Completed`.

Pending and cancelled orders are excluded.

---

## Metabase Dashboard

The original Metabase dashboard contains three
analytical views:

1. November and December Customer Cohort Comparison
2. Non-Returning Customer Analysis
3. Returning Customer Analysis

[View Original Metabase Dashboard (PDF)](./Metabase%20-%20Chohort%20%20Analysis.pdf)

### Dashboard Interpretation

The existing dashboard reports:

| Original Dashboard Metric | Result |
|---|---:|
| Baseline Customers | 96 |
| Returning Customers | 78 |
| Non-Returning Customers | 18 |

The original dashboard remains consistent with the
all-order-status analysis.

The dashboard's churn terminology should be understood
as observed non-return during the available period,
not confirmed permanent customer churn.

The completed-order analysis presented below is a separate,
corrected analytical view. Its results have not been applied
to the original Metabase PDF.

---

## SQL Analysis

The following queries use the original database table
and column names.

They are self-contained analytical queries that can be
executed separately in PostgreSQL without modifying the
original SQL file.

### 01. Order Status Validation

```sql
SELECT
    status,
    COUNT(*) AS total_orders,
    ROUND(
        100.0 * COUNT(*) /
        NULLIF(SUM(COUNT(*)) OVER (), 0),
        2
    ) AS order_share_pct
FROM public."FactOrders"
GROUP BY status
ORDER BY total_orders DESC;
```

### 02. Original All-Order-Status Cohort Analysis

```sql
WITH november_cohort AS (
    SELECT DISTINCT customer_id
    FROM public."FactOrders"
    WHERE order_date >= DATE '2025-11-01'
      AND order_date < DATE '2025-12-01'
      AND customer_id IS NOT NULL
),
december_activity AS (
    SELECT DISTINCT customer_id
    FROM public."FactOrders"
    WHERE order_date >= DATE '2025-12-01'
      AND order_date < DATE '2025-12-13'
      AND customer_id IS NOT NULL
)
SELECT
    COUNT(*) AS cohort_customers,
    COUNT(d.customer_id) AS returning_customers,
    COUNT(*) - COUNT(d.customer_id)
        AS non_returning_customers,
    ROUND(
        100.0 * COUNT(d.customer_id) /
        NULLIF(COUNT(*), 0),
        2
    ) AS observed_repeat_order_rate
FROM november_cohort n
LEFT JOIN december_activity d
    ON n.customer_id = d.customer_id;
```

Expected result:

| Cohort | Returning | Non-Returning | Repeat Rate |
|---:|---:|---:|---:|
| 96 | 78 | 18 | 81.25% |

---

### 03. Corrected Completed-Order Cohort Analysis

```sql
WITH completed_orders AS (
    SELECT
        customer_id,
        order_date
    FROM public."FactOrders"
    WHERE status = 'Completed'
      AND customer_id IS NOT NULL
),
november_cohort AS (
    SELECT DISTINCT customer_id
    FROM completed_orders
    WHERE order_date >= DATE '2025-11-01'
      AND order_date < DATE '2025-12-01'
),
december_activity AS (
    SELECT DISTINCT customer_id
    FROM completed_orders
    WHERE order_date >= DATE '2025-12-01'
      AND order_date < DATE '2025-12-13'
)
SELECT
    COUNT(*) AS cohort_customers,
    COUNT(d.customer_id) AS returning_customers,
    COUNT(*) - COUNT(d.customer_id)
        AS non_returning_customers,
    ROUND(
        100.0 * COUNT(d.customer_id) /
        NULLIF(COUNT(*), 0),
        2
    ) AS completed_order_repeat_rate,
    ROUND(
        100.0 * (COUNT(*) - COUNT(d.customer_id)) /
        NULLIF(COUNT(*), 0),
        2
    ) AS observed_non_return_rate
FROM november_cohort n
LEFT JOIN december_activity d
    ON n.customer_id = d.customer_id;
```

Expected result:

| Cohort | Returning | Non-Returning | Repeat Rate |
|---:|---:|---:|---:|
| 91 | 57 | 34 | 62.64% |

---

### 04. Customer-Level Classification

```sql
WITH november_cohort AS (
    SELECT DISTINCT customer_id
    FROM public."FactOrders"
    WHERE order_date >= DATE '2025-11-01'
      AND order_date < DATE '2025-12-01'
      AND status = 'Completed'
      AND customer_id IS NOT NULL
),
december_activity AS (
    SELECT DISTINCT customer_id
    FROM public."FactOrders"
    WHERE order_date >= DATE '2025-12-01'
      AND order_date < DATE '2025-12-13'
      AND status = 'Completed'
      AND customer_id IS NOT NULL
)
SELECT
    n.customer_id,
    CASE
        WHEN d.customer_id IS NOT NULL
            THEN 'Returning Customer'
        ELSE 'Observed Non-Returning Customer'
    END AS customer_segment
FROM november_cohort n
LEFT JOIN december_activity d
    ON n.customer_id = d.customer_id
ORDER BY n.customer_id;
```

This query produces a customer-level classification
without disclosing names, email addresses, or phone numbers.

---

### 05. Dataset Coverage Validation

```sql
SELECT
    MIN(order_date) AS first_order_date,
    MAX(order_date) AS last_order_date,
    COUNT(*) AS total_order_records,
    COUNT(DISTINCT order_id) AS unique_orders,
    COUNT(DISTINCT customer_id) AS unique_customers
FROM public."FactOrders";
```

This validation establishes the available observation
period before calculating retention-related metrics.

---

## Key Business Insights

### 1. Order Status Influences Customer Metrics

Including all recorded orders produces an observed
repeat order rate of 81.25%.

Restricting both the baseline and observation periods
to completed orders produces a rate of 62.64%.

The difference highlights the importance of establishing
consistent order qualification criteria.

### 2. Completed Purchase Behaviour

A total of 57 out of 91 November customers with completed
orders also had a completed order during the December
observation period.

### 3. Customer Re-Engagement Opportunities

A total of 34 customers from the completed-order cohort
had no completed order during the available December period.

These customers may warrant further investigation,
but should not automatically be classified as churned.

### 4. Observation-Period Limitations

December data ends on December 12, 2025.

A complete calendar month or a defined rolling
observation window would support stronger comparisons
of customer purchasing behaviour.

---

## Business Recommendations

- Establish completed-order-based customer KPIs.
- Monitor repeat purchases using consistent observation windows.
- Investigate customers without subsequent completed orders.
- Evaluate cancellation and pending-order patterns.
- Develop customer re-engagement strategies using validated
  transaction histories.
- Expand the analysis into a multi-month retention matrix.
- Monitor retention across product and customer segments.

These recommendations are proposed analytical actions.
Their business impact has not been independently measured.

---

## Tools & Technologies

| Technology | Application |
|---|---|
| PostgreSQL | Relational Database Management |
| SQL | Data Extraction and Analytical Processing |
| Metabase | Business Intelligence and Visualization |
| GitHub | Documentation and Version Control |

---

## Technical Skills Demonstrated

- Relational Database Design
- Primary and Foreign Keys
- Common Table Expressions (CTEs)
- LEFT JOIN
- COUNT DISTINCT
- Aggregate Functions
- Window Functions
- CASE WHEN
- Date Range Filtering
- Conditional Aggregation
- NULL Handling
- Customer Cohort Analysis
- KPI Validation
- Business Intelligence Reporting

---

## Data Quality & Analytical Limitations

- December data is available only through December 12.
- The analysis measures an active-customer cohort rather
  than a first-purchase acquisition cohort.
- The original dashboard includes all order statuses.
- The revised metrics are restricted to completed orders.
- Observed non-return does not establish permanent churn.
- The original dashboard is a static PDF export.
- The revised analytical results are documented separately
  and do not modify the existing dashboard.
- The source SQL contains customer contact fields.
  Verify that these records are synthetic or appropriately
  anonymized before public distribution.

---

## Repository Structure

```text
ecommerce-cohort-retention-postgresql/
|
|-- README.md
|-- chohort analysis.sql
|-- Metabase - Chohort  Analysis.pdf
```

### Project Resources

- [Original PostgreSQL Script](./chohort%20analysis.sql)
- [Original Metabase Dashboard](./Metabase%20-%20Chohort%20%20Analysis.pdf)

---

## How to Run the Project

1. Create a separate PostgreSQL project database.
2. Download the original SQL script.
3. Execute the table creation and data insertion sections.
4. Apply the relational constraints.
5. Execute the corrected analytical queries from this README.
6. Compare the results with the documented KPI values.
7. Connect PostgreSQL to Metabase to reproduce or extend
   the dashboard.

> The original script contains DROP TABLE statements and
> exploratory SELECT statements that lack statement
> separators. Use a dedicated project database and execute
> the required sections individually.

---

## Future Enhancements

- Multi-month cohort retention matrix
- First-purchase cohort analysis
- Customer Lifetime Value (CLV)
- RFM customer segmentation
- Product-level repeat purchasing analysis
- Revenue-based retention analysis
- Rolling 30-day retention analysis
- Automated Metabase reporting

---

## Author

**Junaed Bogdadi**

Data Analytics | PostgreSQL | Business Intelligence

[GitHub Profile](https://github.com/junaed-bogdadi)

---

*Transforming Customer Data into Meaningful Business Insights.*
