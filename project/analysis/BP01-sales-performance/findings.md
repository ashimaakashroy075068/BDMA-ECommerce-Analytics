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

### 3.2 Monthly Sales Trends — Milestone 6A.2

**Business Question**

How has marketplace sales performance evolved over time?

**Aggregation Pipeline:** [monthly-sales-trends.json](pipelines/monthly-sales-trends.json)

**Aggregation Results:** [monthly-sales-trends-results.json](results/monthly-sales-trends-results.json)

#### 3.2.1 Analytical Methodology

- Consider uniquely matched delivered orders.
- Aggregate merchandise and freight values at the order level.
- Group eligible orders by purchase month using UTC calendar dates.
- Calculate monthly merchandise sales, freight, completed orders, items sold and average order value.

#### 3.2.2 Analytical Results

| KPI | Result |
|---|---:|
| Months with eligible sales | 23 |
| First observed sales month | September 2016 |
| Last observed sales month | August 2018 |
| Total merchandise sales (BRL) | 13,221,498.11 |
| Total freight value (BRL) | 2,198,275.64 |
| Completed orders | 96,478 |
| Items sold | 110,197 |
| Highest sales month | November 2017 |
| Highest monthly sales (BRL) | 989,957.85 |
| Lowest observed positive sales month | December 2016 |
| Lowest observed positive monthly sales (BRL) | 10.90 |

#### 3.2.3 Top Five Sales Months

| Rank | Month | Merchandise Sales (BRL) | Completed Orders |
|---:|---|---:|---:|
| 1 | November 2017 | 989,957.85 | 7,298 |
| 2 | May 2018 | 978,331.58 | 6,747 |
| 3 | April 2018 | 972,542.69 | 6,795 |
| 4 | March 2018 | 953,786.64 | 7,002 |
| 5 | January 2018 | 925,126.08 | 7,072 |

#### 3.2.4 Comparable Period Growth

| Indicator | Result |
|---|---:|
| January–August 2017 sales (BRL) | 2,997,350.22 |
| January–August 2018 sales (BRL) | 7,217,977.12 |
| Absolute sales growth (BRL) | 4,220,626.90 |
| Year-on-year sales growth | 140.81% |
| November 2017 month-on-month growth | 52.83% |

#### 3.2.5 Reconciliation Assessment

All cumulative monthly merchandise sales, freight values, completed orders and items sold exactly reconcile with Milestone 6A.1.

**Reconciliation Status: Passed**

#### 3.2.6 Business Insights

- Comparable period merchandise sales increased by 140.81% between 2017 and 2018.
- November 2017 recorded the highest monthly merchandise sales.
- Monthly sales consistently exceeded BRL 800,000 between January and August 2018.
- The November 2017 sales spike indicates a potential opportunity to investigate seasonal and promotional demand.

#### 3.2.7 Preliminary Business Recommendations

- Align inventory planning with observed demand patterns.
- Prepare logistics capacity for potential peak sales periods.
- Investigate promotional and seasonal demand drivers.
- Monitor monthly merchandise sales, completed orders and average order value.

#### 3.2.8 Proposed Dashboard Visualizations

| KPI | Visualization |
|---|---|
| Monthly merchandise sales | Line chart |
| Monthly completed orders | Column chart |
| Monthly average order value | Line chart |
| Comparable period sales growth | Column chart |

#### 3.2.9 Analytical Limitations

- November 2016 has no eligible sales record in the aggregation output.
- Months without eligible orders are omitted from the original output.
- Dataset boundary months may not represent complete trading periods.
- Unequal annual observation periods must not be directly compared.
- Promotional activity and recurring seasonality have not been independently established.
- Historical sales growth does not guarantee future growth.

**Milestone 6A.2: Completed**

**Next Milestone: 6A.3 — Product Category Performance**
