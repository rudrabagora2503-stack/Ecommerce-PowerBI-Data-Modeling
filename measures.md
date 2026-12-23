# DAX checks for the order-line model

A product filter changes which lines are visible. For an order containing multiple categories, a category selection counts the order once and includes only the selected lines in sales. Average order value under that filter therefore measures category revenue per matching order.

These examples document the calculation logic. Create each measure separately in Power BI Desktop. They assume valid customer and order IDs, net sales in line_total and a per-unit cost in unit_cost.

```dax
total_sales = SUM(fact_order_line[line_total])

total_orders = DISTINCTCOUNT(fact_order_line[order_id])

active_customers = DISTINCTCOUNT(fact_order_line[customer_id])

total_cost =
SUMX(fact_order_line, fact_order_line[quantity] * fact_order_line[unit_cost])

gross_profit = [total_sales] - [total_cost]

gross_profit_margin = DIVIDE([gross_profit], [total_sales])

average_order_value = DIVIDE([total_sales], [total_orders])

repeat_customers =
COUNTROWS(
    FILTER(
        VALUES(fact_order_line[customer_id]),
        CALCULATE(DISTINCTCOUNT(fact_order_line[order_id])) > 1
    )
)

one_time_customers = [active_customers] - [repeat_customers]

repeat_customer_rate = DIVIDE([repeat_customers], [active_customers])

avg_orders_per_customer = DIVIDE([total_orders], [active_customers])

revenue_per_customer = DIVIDE([total_sales], [active_customers])

distinct_products_sold = DISTINCTCOUNT(fact_order_line[product_key])
```

## Checks with slicers cleared

- 23 repeat customers + 24 one-time customers = 47 active customers.
- 23 / 47 = 48.94% repeat customer rate.
- 80 orders − 24 one-time orders = 56 repeat-customer orders.
- 526,644 / 80 = 6,583.05 average order value.

[Return to overview](../README.md)
