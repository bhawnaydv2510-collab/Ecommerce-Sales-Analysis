# E-Commerce Sales & Customer Analytics | Power BI

## Project Overview
An interactive Power BI report for analyzing online sales, orders, customers, products, and regional performance.

## Business Problem
An e-commerce business needs a consolidated view of revenue, order trends, product performance, and customer purchasing patterns.

## Objectives
- Track revenue, profit, orders, and customers.
- Compare performance by product, category, and geography.
- Explore monthly and year-over-year trends.
- Understand repeat purchasing using an explicitly defined customer rule.
- Enable drill-through from summary metrics to detail.

## Data Model
Suggested tables: `Orders`, `OrderDetails`, `Customers`, `Products`, `Geography`, and `Date`. Define primary keys, relationships, and table grain before building measures.

## Tools
Power BI Desktop, Power Query, DAX, data modeling, drill-through, tooltips, bookmarks.

## Report Pages
1. Executive Overview
2. Product & Category Performance
3. Customer Analysis
4. Regional Performance

## Suggested Measures
- Total Revenue
- Total Profit
- Total Orders
- Distinct Customers
- Average Order Value
- Profit Margin
- Revenue Previous Year
- Year-over-Year Revenue Growth

Document the exact business definition for each measure. Use a proper Date table for time intelligence.

## Analysis Workflow
1. Import and profile source data in Power Query.
2. Clean data types, nulls, duplicates, and inconsistent labels.
3. Build a star-schema-style model where appropriate.
4. Create and mark a Date table.
5. Write and validate DAX measures.
6. Design report pages with consistent navigation and accessible labels.
7. Test slicers, drill-through, totals, and filter interactions.

## Key Findings
Populate after validating the report:
- Highest-revenue category: [result]
- Region with strongest sales: [result]
- YoY revenue change: [result]
- Repeat-customer metric and definition: [result]

## Repository Structure
```text
Ecommerce-Sales-PowerBI/
├── README.md
├── data/
├── report/
│   └── Ecommerce_Sales.pbix
└── screenshots/
```

## How to Use
Open the `.pbix` file in Power BI Desktop. If prompted, update data-source paths and refresh the model. Do not publish confidential data.

## Conclusion
This project demonstrates data preparation, dimensional modeling, DAX, and interactive business intelligence reporting.

## Author
[Your Name] | [LinkedIn] | [Portfolio]
