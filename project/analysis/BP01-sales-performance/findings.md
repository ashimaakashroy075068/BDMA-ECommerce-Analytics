# BP01 — Sales and Product Performance

## 1. Business Objective

Identify the primary drivers of marketplace sales, product performance and geographical market contribution.

## 2. Analytical Methodology

- Analysis Tool: MongoDB Compass
- Database: `olist_ecommerce`
- Currency: Brazilian Reais (BRL)
- Eligible Orders: Delivered orders
- Merchandise Sales: Sum of eligible item prices, excluding freight
- Average Order Value: Merchandise sales divided by distinct eligible orders

## 3. Business Analysis Findings

### 3.1 Overall Sales KPIs — Milestone 6A.1

**Business Question**

What is the overall commercial performance of the marketplace across delivered orders?

**Aggregation Pipeline:** [overall-sales-kpis.json](pipelines/overall-sales-kpis.json)

**Aggregation Results:** [overall-sales-kpis-results.json](results/overall-sales-kpis-results.json)

#### 3.1.1 Analytical Results

| KPI | Result |
|---|---:|
| Total merchandise sales (BRL) | 13,221,498.11 |
| Total freight value (BRL) | 2,198,275.64 |
| Combined merchandise and freight (BRL) | 15,419,773.75 |
| Completed orders | 96,478 |
| Items sold | 110,197 |
| Average order value (BRL) | 137.04 |
| Average items per completed order | 1.14 |
| Average merchandise value per item (BRL) | 119.98 |
| Delivered-order merchandise value contribution | 97.28% |

#### 3.1.2 Join Coverage Assessment

| Validation Metric | Result |
|---|---:|
| Distinct item-associated orders | 98,666 |
| Successfully matched orders | 98,666 |
| Unmatched orders | 0 |
| Multiple order matches | 0 |
| Item records accounted for | 112,650 |
| Forward join coverage | 100% |

All order IDs present in the order_items collection successfully matched exactly one document in the orders collection.

#### 3.1.3 Business Insights

- Delivered orders generated BRL 13.22 million in merchandise sales.
- Delivered orders accounted for 97.28% of total recorded merchandise value.
- Average order value was BRL 137.04.
- Customers purchased an average of 1.14 items per completed order.

#### 3.1.4 Preliminary Business Recommendations

- Investigate product bundling and cross-selling opportunities to increase basket size.
- Use the overall average order value as a benchmark for category and geographical performance.
- Monitor merchandise sales and freight values independently.
- Identify high-performing product categories and customer markets through subsequent analysis.

#### 3.1.5 Proposed Dashboard Visualizations

| KPI | Visualization |
|---|---|
| Total merchandise sales | Number chart |
| Completed orders | Number chart |
| Items sold | Number chart |
| Average order value | Number chart |

#### 3.1.6 Analytical Limitations

- Merchandise sales do not represent corporate revenue or profit.
- Financial metrics exclude non-delivered orders.
- Forward join coverage does not establish reverse relationship completeness.
- Order-level financial reconciliation remains deferred.
- Historical findings may not represent current marketplace conditions.
- Proposed commercial strategies require further analysis before implementation.

**Milestone 6A.1: Completed**

**Next Milestone: 6A.2 — Monthly Sales Trends**
