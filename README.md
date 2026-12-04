# E-commerce Data Analytics Project

## Project Overview
This project focuses on analyzing e-commerce business performance using SQL and Power BI. The objective is to transform raw transactional data into meaningful business insights that support data-driven decision-making.

The project covers sales performance, customer behavior, order trends, product performance, and business operations.

## Business Objectives
- Analyze overall e-commerce sales performance.
- Understand customer purchasing behavior.
- Identify repeat and one-time customers.
- Evaluate delivered and cancelled orders.
- Analyze product and category performance.
- Identify business trends and opportunities for improvement.

## Tools & Technologies
- **PostgreSQL:** Data storage, exploration, querying, and validation.
- **SQL:** Joins, CTEs, aggregations, subqueries, and window functions.
- **Power BI:** Data modeling, DAX calculations, and interactive dashboards.
- **Excel:** Data inspection and preliminary analysis.

## Dataset
The project uses an e-commerce dataset containing six tables.

The dataset covers:
- Customer information
- Order transactions
- Order items
- Product information
- Customer analysis
- Other supporting analytical data

## Project Workflow
1. Data collection and importing.
2. Data exploration using PostgreSQL.
3. Data quality checks and validation.
4. SQL-based business analysis.
5. Data modeling in Power BI.
6. DAX measures and calculated columns.
7. Dashboard development.
8. Business insights and recommendations.

## Key Performance Indicators (KPIs)
- Total Customers
- Total Orders
- Delivered Orders
- Cancelled Orders
- Total Sales
- Average Order Value (AOV)
- Repeat Customer Rate
- Customer Segmentation
- Product Performance

## Dashboard
This project includes three interactive dashboards developed using the same underlying dataset.

1. Sales Performance Dashboard
2. Customer Analysis Dashboard
3. Product and Business Performance Dashboard

## Data Validation
PostgreSQL validation results:

| Metric | Validated Result |
|---|---:|
| Total Customers | 796 |
| Total Orders | 1,700 |
| Delivered Orders | 1,018 |
| Cancelled Orders | 149 |

These figures are used as validation references when comparing results in Power BI.

## Key Insights
Insights will be documented after completing the final dashboard analysis.

## Business Recommendations
Recommendations will be based on the final analytical findings, including customer retention, sales improvement, and product performance.

## Project Structure
```text
Ecommerce-Data-Analytics/
│
├── Dataset/
│   ├── customers.csv
│   ├── orders.csv
│   ├── order_items.csv
│   └── products.csv
│
├── SQL/
│   ├── data_exploration.sql
│   ├── data_quality.sql
│   └── business_analysis.sql
│
├── PowerBI/
│   └── ecommerce_dashboard.pbix
│
├── Screenshots/
│   ├── sales_dashboard.png
│   ├── customer_dashboard.png
│   └── product_dashboard.png
│
└── README.md
