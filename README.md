# Sales Overview Dashboard, Power BI

One page on sales orders: how much is being sold, where, through which products, and what state those orders are in.

![Sales overview report](sales-dashboard.png)

## What is in this repo

- `Sales Project.pbix`: the report and the data model (open with Power BI Desktop)
- `Sales Project.mp4`: a short walkthrough of the report for anyone who does not have Power BI Desktop
- `sales-dashboard.png`: the report page

## The model

Two tables:

- `Sales`: the order data, with `OrderDate`, `Territory`, `Status` and a `Product Hierarchy` (category, subcategory, product)
- `Dax Measures`: a separate measures table, so every calculation sits in one place instead of being scattered across the sales table

## Measures

| Measure | What it reports |
| --- | --- |
| Total Amount | Value of the orders in scope |
| Total Tax | Tax on those orders |
| Total Freight | Freight charged on those orders |
| Total Due | The amount due on the orders |
| # Orders | Count of orders |
| # Order Details | Count of order lines |

All six are DAX measures, so they respond to the slicers and cross-filters on the page.

## The report page

- Six KPI cards across the top: Total Due, # Orders, Total Tax, Total Amount, # Order Details, Total Freight
- Line chart: order volume over `OrderDate`, which shows the drop and recovery across 2014
- Pie chart: share of orders by `Status`, split into approved, in process, shipped, cancelled, rejected and backordered
- Treemap: order lines by product hierarchy, so the biggest product groups are visible at a glance
- Combo chart: orders counted on one axis and total amount valued on the other, by `Territory`, because the two tell different stories

## What I would add next

- A date table with year, quarter and month, so time intelligence works properly
- A margin measure, once cost data is in the model
- A second page for customer-level analysis

## How to open it

Download the `.pbix` and open it in Power BI Desktop. The walkthrough video plays in the browser if you only want to see the report.
