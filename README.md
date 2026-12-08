# E-commerce SQL and Tableau Sales Analysis

A SQL and Tableau portfolio project analyzing sales data from a multi-table e-commerce dataset. The project covers querying a relational database in MySQL and visualizing the results in an interactive Tableau Public dashboard.

**Interactive Dashboard:** [E-commerce Sales Performance: Revenue, Products, and Customers](https://public.tableau.com/app/profile/mantasha.idrisi3843/viz/E-commerceSalesPerformanceRevenueProductsandCustomers/Dashboard1?publish=yes)

## Dataset

The data is organized in the `sql_practice` schema with five tables:

| Table | Description |
|---|---|
| `customers` | Customer records, identified by customer ID |
| `products` | Product catalog, including product names |
| `employees` | Employee records |
| `orders` | Order header records, including order dates |
| `order_items` | Line items for each order, with quantity and unit price |

## Repository Structure

```
.
├── README.md
├── SQL_PRACTICE.sql
├── SQL_Practice_Queries.md
└── data/
    ├── customers.csv
    ├── products.csv
    ├── employees.csv
    ├── orders.csv
    └── order_items.csv
```

## SQL Skills Demonstrated

- `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`
- `INNER` and `LEFT` `JOIN`s across multiple tables
- Window functions
- Aggregate functions for revenue and customer analysis

The full set of 60 queries is in `SQL_PRACTICE.sql`, with explanations in `SQL_Practice_Queries.md`.

## Tableau Dashboard

The dashboard has three views:

1. **Monthly Revenue:** Total revenue by month across the full dataset
2. **Top Products:** The 10 products with the highest revenue
3. **Top Customers:** The 10 customers with the highest revenue

Revenue is calculated as quantity multiplied by unit price from `order_items`.

## Key Findings

- Total revenue across all orders is 632,606,182.
- Revenue peaked in April 2022 at 58,686,432.
- The top 10 products account for 27.5% of total revenue, with Pulse Headphone leading at 21,837,437.
- The top 10 customers account for 3.9% of total revenue, with CUST00445 the highest at 2,626,330.

## Tools

- MySQL
- Tableau Public
- GitHub

## Author
Mantasha Idrisi 
Mantasha Idrisi
- GitHub: [github.com/imantasha](https://github.com/imantasha)
- LinkedIn: [linkedin.com/in/imantasha](https://linkedin.com/in/imantasha)
