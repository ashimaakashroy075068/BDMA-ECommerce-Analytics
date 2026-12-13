# BP01 - Sales and Product Performance Dashboard

## 1. Business Objective

Analyze historical merchandise sales, completed orders,
sales trends and product category performance across
the Olist Brazilian E-Commerce Marketplace.

## 2. Dashboard Information

- Dashboard: BP01 - Sales & Product Performance
- Platform: MongoDB Atlas Charts
- Database: olist_ecommerce
- Analysis period: September 2016 to August 2018
- Currency: Brazilian Real (BRL)
- Total charts: 7
- Status: Completed

## 3. Analytical Data Sources

| Collection | Documents |
|---|---:|
| analytics_sales_base | 110197 |
| analytics_category_summary | 74 |

The sales base contains delivered order items only.
Merchandise sales exclude freight charges.

## 4. Chart Configurations

### CH01 - Total Merchandise Sales

- Chart type: Number
- Data source: analytics_sales_base
- Field: price
- Aggregation: SUM
- Additional filters: None
- Validated output: BRL 13,221,498.11

### CH02 - Total Completed Orders

- Chart type: Number
- Primary data source: analytics_sales_base
- Field: order_id
- Aggregation: Distinct Count
- Alternative: Count delivered orders from orders collection
- Validated output: 96,478

Each completed order must be counted only once.

### CH03 - Total Items Sold

- Chart type: Number
- Data source: analytics_sales_base
- Field: _id
- Aggregation: COUNT
- Additional filters: None
- Validated output: 110,197

Each document represents one delivered order item.

### CH04 - Average Order Value (BRL)

- Chart type: Number
- Data source: analytics_sales_base
- Method: Aggregate merchandise prices at order level
- Aggregation: Mean order merchandise value
- Validated output: BRL 137.04

Formula:

Average Order Value =
Total Merchandise Sales / Distinct Completed Orders

Calculation:

13,221,498.11 / 96,478 = 137.04 (rounded)

Average item price must not be substituted for AOV.

### CH05 - Monthly Merchandise Sales Trend

- Chart type: Line
- Data source: analytics_sales_base
- X-axis: order_purchase_timestamp
- Date binning: Month and Year
- Y-axis: price
- Aggregation: SUM
- Sort order: Chronological ascending
- Additional filters: None

Validation benchmarks:

| Month | Merchandise Sales (BRL) |
|---|---:|
| January 2017 | 111798.36 |
| August 2017 | 558061.61 |
| November 2017 | 989957.85 |
| January 2018 | 925126.08 |
| May 2018 | 978331.58 |
| August 2018 | 837310.08 |

November 2017 represents the peak monthly sales period.

### CH06 - Top 10 Product Categories by Sales

- Chart type: Horizontal Bar
- Data source: analytics_category_summary
- Category: product_category
- Value: category_merchandise_sales
- Aggregation: SUM
- Sort order: Descending by merchandise sales
- Category limit: 10

| Rank | Product Category | Merchandise Sales (BRL) |
|---:|---|---:|
| 1 | health_beauty | 1233131.72 |
| 2 | watches_gifts | 1166176.98 |
| 3 | bed_bath_table | 1023434.76 |
| 4 | sports_leisure | 954852.55 |
| 5 | computers_accessories | 888724.61 |
| 6 | furniture_decor | 711927.69 |
| 7 | housewares | 615628.69 |
| 8 | cool_stuff | 610204.10 |
| 9 | auto | 578966.65 |
| 10 | toys | 471286.48 |

### CH07 - Product Category Sales Contribution

- Chart type: Donut
- Data source: analytics_category_summary
- Label: category_group
- Arc: merchandise_sales
- Aggregation: SUM
- Total segments: 6

The five leading product categories are retained
individually. The remaining 69 category groups
are consolidated into Others.

| Category | Sales Contribution (%) |
|---|---:|
| health_beauty | 9.33 |
| watches_gifts | 8.82 |
| bed_bath_table | 7.74 |
| sports_leisure | 7.22 |
| computers_accessories | 6.72 |
| Others | 60.17 |

Total merchandise sales remain the denominator
for all contribution percentages.

## 5. Dashboard Layout

### Row 1 - Key Performance Indicators

- CH01: Total Merchandise Sales
- CH02: Total Completed Orders
- CH03: Total Items Sold
- CH04: Average Order Value

### Row 2 - Sales Trend

- CH05: Monthly Merchandise Sales Trend

### Row 3 - Product Category Analysis

- CH06: Top 10 Product Categories by Sales
- CH07: Product Category Sales Contribution

## 6. Dashboard Validation

| Validation Parameter | Result |
|---|---|
| Merchandise sales reconciliation | Passed |
| Completed orders reconciliation | Passed |
| Items sold reconciliation | Passed |
| Average order value reconciliation | Passed |
| Monthly sales trend | Validated |
| Product category ranking | Validated |
| Sales contribution visualization | Validated |
| Dashboard layout | Completed |
| Dashboard screenshot | Captured |

## 7. Preliminary Business Findings

- Delivered merchandise sales total BRL 13.22 million.
- The marketplace recorded 96,478 completed orders.
- Average merchandise order value was BRL 137.04.
- November 2017 recorded the highest monthly sales.
- Health and Beauty was the leading product category.
- The leading five categories contributed approximately
  39.83% of total merchandise sales.
- The remaining category groups contributed 60.17%.

## 8. Preliminary Recommendations

- Plan inventory and fulfilment capacity ahead of
  anticipated high-demand periods.
- Prioritize availability in leading product categories.
- Explore product bundling and cross-selling.
- Maintain product category diversification.

## 9. Analytical Limitations

- The dataset represents historical marketplace activity.
- Merchandise sales do not represent corporate profit.
- Freight charges are excluded from merchandise sales.
- Category-order counts are not additive across categories.
- Geographic sales analysis was deferred under the
  accelerated analytical scope.
- Historical associations do not establish causation.
- The leading five categories are fixed for the
  validated historical dataset.

## 10. Dashboard Screenshot

![BP01 Sales and Product Performance Dashboard](screenshots/BP01-Dashboard.webp)

## 11. Completion Status

- [x] CH01 created and validated
- [x] CH02 created and validated
- [x] CH03 created and validated
- [x] CH04 created and validated
- [x] CH05 created and validated
- [x] CH06 created and validated
- [x] CH07 created and validated
- [x] Dashboard layout finalized
- [x] Dashboard screenshot captured

Milestone 7A Status: Completed
