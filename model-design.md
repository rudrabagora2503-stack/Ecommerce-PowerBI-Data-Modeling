# Model design and relationship checks

[Open the model diagram](model.webp) · [Return to the overview](../README.md)

## Fact tables

Grain means what one row represents. The entries below describe the intended grain inferred from the available fields. Candidate keys still need uniqueness checks against the source data.

| Table | Intended row level | Modelling decision or check |
|---|---|---|
| `fact_order_line` | One product line on an order | Check order ID and line ID together. Sum line totals and count distinct orders. |
| `fact_order_process` | An order or invoice lifecycle | Check whether an order can have more than one invoice before calculating average delivery time. |
| `fact_inventory` | Product and month | Confirm whether units represent a snapshot. If so, use a closing balance across months. |
| `fact_campaign_spend` | Campaign and date | Check for multiple campaigns on the same date before deciding relationship cardinality. |
| `fact_promotion_coverage` | Campaign and product pair | The pair records eligibility. It does not establish which campaign caused a sale. |
| `fact_sales_target` | Target amount associated with a date | The diagram shows this table disconnected. Confirm the target period before comparing targets with sales. |

## Dimensions

| Table | Role in the model |
|---|---|
| `dim_products` | Product key connects order lines, inventory and promotion coverage. Category and brand provide groupings. |
| `dim_customer` | Customer attributes group order lines and order processing records. |
| `dim_campaign` | Campaign details group advertising spend and promoted products. |
| `dim_date` | Calendar intended for date filtering. Verify coverage and the date values used by each fact. |
| `dim_geo` | City and region provide billing and shipping views of the same transaction. |
| `dim_orders_flag` | Groups order attributes such as sales channel for filtering order lines. |

The separate measures and security tables are supporting objects. They are excluded from the six-fact, six-dimension count. The diagram alone does not establish that row-level security was tested.

## How to review the relationships

- **Products.** Select a category and compare sales against a direct sum of matching order lines. Check unmatched product keys separately from matched products with an empty category.
- **Customers.** For a customer with several lines on one order, confirm the order count stays at one. A second distinct order in the same selection should move the customer into the repeat group.
- **Geography.** Find an order whose billing and shipping cities differ. Check which region receives its sales through the active relationship and name the visual accordingly.
- **Dates.** Check that each calendar day is unique, that the calendar spans every order date and that join values have matching time components. Verify monthly totals against order-date bins and inspect the blank group separately.
- **Filter direction.** Review any relationship that lets a fact filter a shared dimension. A campaign selection should not silently restrict sales to campaign spending dates.

These are review steps. The source tables and final PBIX are required to verify them independently.
