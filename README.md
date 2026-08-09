# SCM Business Intelligence Dashboard — Power BI

A client-facing supply chain business intelligence report built in Power BI on top of a MySQL-modeled dataset, using the DataCo Supply Chain dataset (Kaggle, ~89,000 rows).

## Overview

This project analyzes supply chain performance to answer business questions around:
- Product / category / department performance and profitability
- Late delivery risk and its drivers
- Order fulfillment leakage (canceled, fraud, payment review)
- On-time delivery performance
- Discount strategy vs. profit margin

## Pipeline

**MySQL → Power BI.** Raw data was staged and modeled in MySQL first — cleaned into a star schema (fact table + conformed dimensions) — before being connected live to Power BI. All DAX measures were authored on top of this model; no transformation logic lives only in Power Query. This was a deliberate choice to keep the data model transparent, auditable, and reusable independent of the BI tool.

## Data Model

Star/snowflake schema:
- **Fact table:** `fact_orders` (order-item grain — sales, discount, profit, shipping days, late delivery flag)
- **Dimensions:** `customer`, `product` → `category` → `department` (snowflaked hierarchy), `geography`, `date`, `order_attributes` (Market, Shipping Mode, Order Status)

## Dashboard Pages

| Page | Purpose |
|---|---|
| **Exec** | KPIs, revenue/profit trend with forecast, department/category performance, department profit trend over time |
| **Operations** | Order status, order value bridge, delivery performance, customer segmentation |
| **Key Influencers** | Statistical key-influencer analysis for late delivery risk, order value at risk, and gross revenue |
| **Business Explorer** | Department profit table, decomposition tree, and discount-rate-vs-margin analysis by department and category |

## Screenshots

<!-- Add dashboard screenshots below -->

### Exec
<img width="1502" height="842" alt="Executive" src="https://github.com/user-attachments/assets/b4c44f84-235e-4770-91db-d9b676e3402e" />

### Operations
<img width="1407" height="841" alt="Operations" src="https://github.com/user-attachments/assets/449756e6-a412-4961-b66f-1bc3cf67bbeb" />

### Key Influencers
<img width="1452" height="852" alt="Key Influencers" src="https://github.com/user-attachments/assets/071d515b-d95c-4b0b-b5f3-66284b8e84f2" />


### Business Explorer
<img width="1436" height="846" alt="Business Explorer" src="https://github.com/user-attachments/assets/9b9bfae1-6fe2-4af6-8514-e25f54d8a065" />


## Key Business Insights

- **Late delivery risk is driven almost entirely by Shipping Mode**, not by product, region, discount level, or customer segment. First Class shipments show the highest risk by a wide margin — a statistically confirmed finding (Key Influencers), not just an observed pattern.
- **~$1.75M in order value (5.3% of gross revenue) is currently at risk** — held in Canceled, Suspected Fraud, or Payment Review status — concentrated disproportionately in the Fan Shop and Apparel departments.
- **Fan Shop and Apparel have held the #1 and #2 profit rank in every quarter** from 2015–2017 (confirmed via a Ribbon chart) — a stable, durable pattern rather than a recent or temporary shift.
- **Discounting appears largely uniform across the catalog.** At both department and category level, the highest-volume segments cluster tightly around the same discount rate and profit margin — limited evidence of a differentiated pricing strategy today.
- **Data quality issues in the source were surfaced, not silently corrected** — including a category-to-department mapping anomaly, a revenue reconciliation gap (resolved via a Gross vs. Confirmed Revenue framework), and a confirmed data corruption pattern in the final months of the dataset (order-item grain breakdown), which led to those months being excluded from the reporting window (Jan 2015–Aug 2017).

## Tools Used

- Power BI Desktop (report authoring, DAX)
- MySQL (staging, data modeling)
- Kaggle DataCo Supply Chain dataset

## Notes

This is a self-directed portfolio/client project. Data quality findings are documented transparently rather than corrected in the source, consistent with the reporting principle used throughout the project: raw data is left as-is, with anomalies surfaced as business insights.
