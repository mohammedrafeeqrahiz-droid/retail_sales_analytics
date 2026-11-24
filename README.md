# Retail Sales Analytics Project

## Project Overview

This project analyses retail sales data to understand business performance, product sales, customer behaviour, and monthly sales trends.

The project uses PostgreSQL for data storage and SQL for data analysis. Power BI is used to create an interactive dashboard that helps understand sales performance and supports business decision-making.

### Key Metrics (Jan–Jun 2026)

| Metric | Value |
|---|---|
| Total Revenue | ₹391,960 (about ₹392K) |
| Total Orders | 20 |
| Total Customers | 10 |
| Average Order Value | ₹19,598 (about ₹19.6K) |
| Average Price per Unit | ₹3.44K |
| Total Units Sold | 114 |

> **Note:** *Average Order Value* (₹19.6K) is revenue divided by orders. *Average Price* (₹3.44K, shown on the Customer Overview page) is revenue divided by units sold. They are different metrics.

## Business Problem

The business wants to understand:

- Overall sales performance
- Monthly revenue trends
- Best-performing products
- Revenue contribution by category
- Customer purchasing performance
- Sales contribution by city

## Objectives

- Analyse retail sales data using SQL
- Identify revenue trends
- Understand product performance
- Analyse customer performance
- Create an interactive Power BI dashboard
- Generate business insights and recommendations

## Tools Used

- PostgreSQL
- SQL
- Power BI Desktop
- GitHub

## Dataset

The dataset contains information related to:

- Customers
- Orders
- Products
- Order Items
- Returns

## Project Structure

```
retail sales analysis project/
│
├── sql/
│   ├── create_tables.sql
│   ├── data_analysis_queries.sql
│   └── business_questions.sql
│
├── power bi/
│   └── retail sale analytics.pbix
│
├── screenshots/
│   ├── customer_overview.png
│   ├── sale_overview.png
│   ├── sales_trend.png
│   └── top_selling_products_report.png
│
├── Documentation/
│
└── README.md
```

| Folder / File | Description |
|---|---|
| `sql/create_tables.sql` | Creates the database tables (customers, orders, products, order items, returns) |
| `sql/data_analysis_queries.sql` | SQL queries used to analyse revenue, orders, products and customers |
| `sql/business_questions.sql` | SQL queries that answer the business questions listed above |
| `power bi/retail sale analytics.pbix` | Interactive four-page Power BI dashboard |
| `screenshots/` | Preview images of each dashboard page |
| `Documentation/` | Business analysis and supporting documents |

## Project Workflow

1. Created and organised the PostgreSQL database.
2. Imported and validated the data.
3. Used SQL joins and aggregations to analyse sales.
4. Calculated revenue, order count, and product performance.
5. Connected PostgreSQL to Power BI.
6. Created an interactive four-page dashboard.
7. Analysed the dashboard and generated business insights.

## How to Use This Project

1. Open PostgreSQL and run `sql/create_tables.sql` to create the tables.
2. Import the data into the created tables.
3. Run `sql/data_analysis_queries.sql` and `sql/business_questions.sql` to reproduce the analysis.
4. Open `power bi/retail sale analytics.pbix` in Power BI Desktop.
5. Update the PostgreSQL connection (server and database name) and click **Refresh**.

## Dashboard Pages

### 1. Customer Overview
Shows total customers, total units sold, average price and total revenue, along with a customer table (city, state, average order value, total revenue, units sold), top customers by revenue and revenue by city.

### 2. Sale Overview
Displays total revenue, total orders, average order value, monthly revenue, revenue by category and revenue by city. Slicers let users filter the whole page.

### 3. Sales Trend
Shows monthly revenue, month-over-month comparison and monthly order counts, with a date range slicer.

### 4. Top Selling Products Report
Shows revenue and units sold by product and category, so high-revenue products can be compared against high-volume products.

## Key SQL Concepts Used

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- JOIN
- Aggregate Functions
- CASE WHEN
- Common Table Expressions (CTEs)
- Window Functions
- Date Functions

## Key Insights

- **Highest revenue category:** Electronics generates about ₹0.30M, roughly 76% of the ₹391,960 total, from only 22% of units sold (25 of 114). Furniture follows at about ₹70K (18%), while Stationery and Accessories contribute about 3% each, even though Stationery makes up 58% of units sold.
- **Top-performing product:** The Laptop alone earns about ₹220K, around 56% of total revenue, and Laptop plus Monitor together account for about 72%. By units, Notebook Pack and Pen Set lead with 33 units each (about 29% apiece) but add very little revenue.
- **Customer and city performance:** The top 3 customers (Aisha Khan ₹127.7K, Arun Kumar ₹72K, Priya Nair ₹63.9K) generate 67% of revenue. Mangaluru, Kochi and Mysuru are the top cities, Karnataka contributes about 55% of revenue, and Delhi is the weakest city at ₹3,940.
- **Monthly revenue:** Revenue peaked in May (about ₹88K) after dipping to about ₹48K in March, then dropped to about ₹36K in June, roughly 58% below May. Orders stayed flat at 3–4 per month, so the swings come from order value rather than order count (May: about ₹29K per order; June: about ₹9K per order).

## Recommendations

- **Category analysis:** Electronics is the main revenue engine, so protect its stock and pricing. Grow Furniture as a second revenue engine, and bundle low-revenue Accessories and Stationery items with Electronics purchases to raise average order value.
- **Product performance:** Keep Laptops and Monitors consistently in stock and promoted, since a single missed laptop order moves monthly revenue sharply. Promote mid-priced items such as the Office Chair and Study Desk, and offer bulk or business pricing on high-volume Notebook Packs and Pen Sets to turn volume into revenue.
- **Customer analysis:** Set up a key-account plan for the top 3 customers, who drive 67% of revenue. Run repeat-purchase offers, since customers placed only 1–3 orders each in six months, and launch local campaigns in weaker cities such as Delhi, Jaipur and Mumbai.

## Dashboard Preview

### Customer Overview
![Customer Overview](screenshots/customer_overview.png)

### Sale Overview
![Sale Overview](screenshots/sale_overview.png)

### Sales Trend
![Sales Trend](screenshots/sales_trend.png)

### Top Selling Products Report
![Top Selling Products Report](screenshots/top_selling_products_report.png)

## Conclusion

This project demonstrates practical skills in SQL, PostgreSQL, data analysis, data visualisation, Power BI dashboard development, and business insight generation. The analysis shows that revenue depends heavily on a few high-value electronics products, a small group of customers and the southern cities. Reducing that dependence, lifting repeat orders, and building revenue from the high-volume but low-value product lines are the clearest next steps for the business."# retail_sales_analytics" 
