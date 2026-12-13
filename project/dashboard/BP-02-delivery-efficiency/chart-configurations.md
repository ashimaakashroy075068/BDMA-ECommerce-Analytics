# BP02 - Delivery and Operational Efficiency Dashboard

## 1. Business Objective

Evaluate marketplace delivery performance, order
fulfilment efficiency, delivery punctuality and
historical changes in delivery duration.

## 2. Dashboard Information

- Dashboard: BP02 - Delivery & Operational Efficiency
- Platform: MongoDB Atlas Charts
- Database: olist_ecommerce
- Data source: orders
- Dataset period: 2016-2018
- Total charts: 5
- Status: Completed

## 3. Analytical Population

| Population | Order Count |
|---|---:|
| Total marketplace orders | 99441 |
| Delivered orders | 96478 |
| Non-delivered orders | 2963 |
| Delivered orders with missing delivery timestamps | 8 |
| Eligible delivered orders | 96470 |

Order status distribution uses all marketplace orders.

Delivery duration and punctuality metrics use eligible
delivered orders with the required valid timestamps.

## 4. Chart Configurations

### CH08 - Average Delivery Duration (Days)

- Chart type: Number
- Data source: orders
- Filter: Delivered orders with valid purchase and delivery dates
- Calculated field: delivery_duration_days
- Aggregation: MEAN
- Decimal places: 2
- Actual output: 12.56 days

Formula:

Delivery Duration =
(Customer Delivery Timestamp - Purchase Timestamp)
 / 86400000

Date subtraction returns milliseconds, which are
converted into fractional days.

### CH09 - On-Time Delivery Rate (%)

- Chart type: Number
- Data source: orders
- Filter: Delivered orders with valid actual and estimated dates
- Calculated field: on_time_delivery
- Aggregation: MEAN
- Decimal places: 2
- Actual output: 91.99%

An order is classified as on time when its actual
delivery calendar date is on or before its estimated
delivery calendar date.

Calendar dates are compared using UTC.

Eligible on-time orders receive a value of 100.
Eligible late orders receive a value of 0.

### CH10 - Late Delivery Rate (%)

- Chart type: Number
- Data source: orders
- Filter: Delivered orders with valid actual and estimated dates
- Calculated field: late_delivery
- Aggregation: MEAN
- Decimal places: 2
- Actual output: 8.01%

An order is classified as late when its actual
delivery calendar date exceeds its estimated
delivery calendar date.

Eligible late orders receive a value of 100.
Eligible on-time orders receive a value of 0.

Reconciliation:

91.99% + 8.01% = 100.00%

### CH11 - Order Status Distribution

- Chart type: Donut
- Data source: orders
- Label: order_status
- Arc: order_id
- Aggregation: COUNT
- Additional filters: None
- Total categories: 8

Previously validated order status distribution:

| Order Status | Order Count | Percentage |
|---|---:|---:|
| delivered | 96478 | 97.02% |
| shipped | 1107 | 1.11% |
| canceled | 625 | 0.63% |
| unavailable | 609 | 0.61% |
| invoiced | 314 | 0.32% |
| processing | 301 | 0.30% |
| created | 5 | 0.01% |
| approved | 2 | 0.00% |
| Total | 99441 | 100.00% |

### CH12 - Monthly Average Delivery Duration

- Chart type: Line
- Data source: orders
- Filter: Delivered orders with valid purchase and delivery dates
- X-axis: order_purchase_timestamp
- Date binning: Month and Year
- Y-axis: delivery_duration_days
- Aggregation: MEAN
- Sort order: Chronological ascending

Delivery duration is calculated using the same
methodology as CH08.

Orders are grouped by purchase month rather than
delivery month.

Approximate observations from the dashboard:

| Period | Average Delivery Duration |
|---|---|
| September 2016 | Approximately 55 days |
| December 2016 | Approximately 5 days |
| January-October 2017 | Approximately 11-15 days |
| February 2018 | Approximately 17 days |
| August 2018 | Approximately 8 days |

These values are visual estimates from the dashboard
and should not be treated as exact exported results.

Early months contain very few orders and may not
represent overall marketplace delivery performance.

## 5. Dashboard Layout

### Row 1 - Delivery Performance Indicators

- CH08: Average Delivery Duration
- CH09: On-Time Delivery Rate
- CH10: Late Delivery Rate

### Row 2 - Operational Performance

- CH11: Order Status Distribution
- CH12: Monthly Average Delivery Duration

## 6. Dashboard Validation

| Validation Parameter | Result |
|---|---|
| Average delivery duration | 12.56 days |
| On-time delivery rate | 91.99% |
| Late delivery rate | 8.01% |
| Combined delivery rate | 100.00% |
| Order status distribution | Validated |
| Monthly delivery trend | Validated |
| Dashboard layout | Completed |
| Dashboard screenshot | Captured |

KPI values were obtained from MongoDB Atlas Charts.

The dashboard screenshot confirms the displayed KPI
values and the presence of all five visualizations.

## 7. Preliminary Business Findings

- Average delivery duration was 12.56 days.
- 91.99% of eligible delivered orders arrived on time.
- 8.01% of eligible delivered orders arrived late.
- 97.02% of all marketplace orders had delivered status.
- Monthly delivery duration generally declined towards
  the end of the observation period.
- Early monthly delivery averages are affected by
  limited order volumes.

## 8. Preliminary Recommendations

- Investigate operational bottlenecks associated with
  late deliveries.
- Improve shipment tracking and delivery monitoring.
- Establish measurable delivery duration targets.
- Monitor delivery performance during high-demand periods.
- Improve the accuracy of estimated delivery dates.
- Investigate unsuccessful order fulfilment outcomes.

## 9. Analytical Limitations

- The dataset represents historical marketplace activity.
- Eight delivered orders with missing delivery timestamps
  are excluded from applicable delivery calculations.
- Delivery punctuality is assessed using calendar dates
  rather than exact delivery timestamps.
- Monthly averages are influenced by monthly order volumes.
- Seller-level and geographic delivery analyses were
  deferred under the accelerated analytical scope.
- Observed trends do not establish causal relationships.
- Overall delivered-order proportion and on-time delivery
  rate have different analytical denominators.

## 10. Dashboard Screenshot

![BP02 Delivery and Operational Efficiency Dashboard](screenshots/BP02-Dashboard.png)

## 11. Completion Status

- [x] CH08 created and validated
- [x] CH09 created and validated
- [x] CH10 created and validated
- [x] CH11 created and validated
- [x] CH12 created and validated
- [x] Delivery rate reconciliation completed
- [x] Dashboard layout finalized
- [x] Dashboard screenshot captured

Milestone 7B Status: Completed
