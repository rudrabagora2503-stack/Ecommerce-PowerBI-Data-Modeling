# E-commerce Data Modelling in Power BI

How do you count an order once when it contains several products? And how do you compare sales with inventory without repeating the same stock balance for every sale?

I built a Power BI model for a fictional e-commerce business around these questions. I used **Power Query** to clean and transform the source tables, **Power BI Model View** to define relationships, and **DAX** to calculate measures at the right level of detail. Two report pages demonstrate how the model responds to filters.

[Explore the Power BI file](PowerBI/Ecommerce_Data_Model.pbix) · [View DAX measures](docs/measures.md)

## Model architecture

The model uses star schema principles across **six fact tables and six dimensions**. Separate fact tables preserve the detail of each business process. Shared dimensions let a product selection filter both order lines and inventory without joining those facts directly.

[![E-commerce model with fact tables in blue, dimensions in green and supporting tables in purple](docs/model.svg)](docs/model.png)

The diagram shows selected fields and relationship paths from a development snapshot. Open it to zoom in. The measures and security tables are supporting objects and are excluded from the twelve business tables.

### Fact tables

The intended grain describes what a row represents. The table below distinguishes the design from details that still need source-level checks.

| Table | Intended grain | Why it matters |
|---|---|---|
| `fact_order_line` | One product line within an order | Sum line totals for sales and count distinct order IDs for order volume. |
| `fact_order_process` | Order or invoice lifecycle | Check whether an order can have multiple invoices before averaging delivery times. |
| `fact_inventory` | Product by month | If units are month-end balances, use the closing balance across months. |
| `fact_campaign_spend` | Campaign by date | Keep advertising costs separate from product sales to avoid duplicating spend. |
| `fact_promotion_coverage` | Campaign and product pair | Identify eligible products without assuming the campaign caused a purchase. |
| `fact_sales_target` | Target amount by date | Confirm the target period before comparing it with actual sales. |

### Dimensions and filter paths

| Dimension | Role |
|---|---|
| `dim_products` | Groups order lines, inventory and promotion coverage by product, brand and category. |
| `dim_customer` | Connects customer attributes to purchases and order processing. |
| `dim_date` | Provides a shared calendar for date-based comparisons. See the limitations below. |
| `dim_geo` | Supports billing and shipping locations. The active relationship determines which location a region filter uses. |
| `dim_campaign` | Connects campaign details to spending and product coverage. |
| `dim_orders_flag` | Groups orders by attributes such as sales channel. |

## How the model affects the numbers

A product can appear on many order lines. With a one-to-many relationship, a category filter on the product dimension selects the matching lines. If one order includes products from two categories, it contributes to both category counts but only once to the overall order count. **Adding category order counts can therefore overstate total orders.**

The same principle applies to repeat customers. A customer who ordered once in each of two categories qualifies as a repeat customer across both categories, but as a one-time customer when either category is selected alone.

With slicers cleared, the sample contains **80 orders from 47 customers**. Of those customers, 23 placed multiple orders and 24 placed one order each. That gives a repeat customer rate of **48.94%**. The [DAX documentation](docs/measures.md) includes the calculations and checks.

## Report previews

### Executive Overview

Sales, gross profit and margin by month, with regional and product category comparisons.

![Executive Overview report](dashboards/executive_overview.png)

### Customer & Product Intelligence

Product revenue and profitability, repeat purchasing and customer-level order summaries.

![Customer and Product Intelligence report](dashboards/customer_product.png)

## How to explore the model

1. Download the [PBIX file](PowerBI/Ecommerce_Data_Model.pbix) and open it in Power BI Desktop.
2. In Model View, trace the relationships from `dim_products` to the order-line and inventory tables.
3. In Report View, select a product category and compare the order count and repeat customer rate with the unfiltered results.

## Known limitations

- The calendar relationship returned unmatched order dates during testing. Monthly visuals use order-date bins. Calendar-based month-over-month growth remains unresolved.
- The model snapshot shows a disconnected sales target table. The report excludes target achievement comparisons.
- A blank product category appeared during testing. Missing category labels and unmatched product keys still need investigation.

**Author**

**Rudra Bagora**  
BS in Data Science and Artificial Intelligence  
Indian Institute of Technology Jodhpur

Interested in Data Analytics, Machine Learning, Data Science and Quantitative Finance.

[GitHub](https://github.com/rudrabagora2503-stack)
