# BP05 - Integrated Marketplace Performance

## 1. Business Objective

To integrate commercial performance, delivery efficiency,
customer satisfaction and customer purchasing behaviour
to support strategic decision-making for the Olist
E-Commerce Marketplace.

This dashboard represents the shared group business
problem and combines findings from BP01 through BP04.

## 2. Dashboard Information

| Parameter | Description |
|---|---|
| Dashboard name | BP05 - Integrated Marketplace Performance |
| Platform | MongoDB Atlas Charts |
| Database | olist_ecommerce |
| Business problem | BP05 |
| Ownership | Shared group business problem |
| Total charts | 4 |
| Chart identifiers | CH22-CH25 |
| Implementation status | Completed |

## 3. Analytical Data Sources

| Collection | Documents | Purpose |
|---|---:|---|
| analytics_sales_base | 110197 | Merchandise sales |
| customers | 99441 | Customer purchasing behaviour |
| analytics_delivery_review_summary | 2 | Integrated delivery and satisfaction metrics |

The integrated analytical collection was created by
joining orders and order_reviews using order_id.

The collection contains one summary document for
on-time deliveries and one for late deliveries.

## 4. Chart Configurations

### 4.1 CH22 - Total Merchandise Sales (BRL)

| Parameter | Configuration |
|---|---|
| Chart type | Number |
| Data source | analytics_sales_base |
| Field | price |
| Aggregation | SUM |
| Decimal places | 2 |
| Prefix | R$ |
| Query | Not required |

**Validated result:** R$13,221,498.11

This represents the merchandise value of delivered
orders, excluding freight.

The result reconciles with CH01 in BP01.

### 4.2 CH23 - Repeat Purchase Rate (%)

| Parameter | Configuration |
|---|---|
| Chart type | Number |
| Data source | customers |
| Field | repeat_customer |
| Aggregation | MEAN |
| Decimal places | 2 |
| Suffix | % |

#### Query

```json
[
  {
    "$group": {
      "_id": "$customer_unique_id",
      "purchase_count": {
        "$sum": 1
      }
    }
  },
  {
    "$project": {
      "_id": 0,
      "repeat_customer": {
        "$cond": [
          {
            "$gte": ["$purchase_count", 2]
          },
          100,
          0
        ]
      }
    }
  }
]
```

**Validated result:** 3.12%

The result represents 2997 repeat customers out of
96096 unique customers.

Customer records across all order statuses are used
as a proxy for purchasing behaviour.

The result reconciles with CH20 in BP04.

### 4.3 CH24 - Average Review Score by Delivery Status

| Parameter | Configuration |
|---|---|
| Chart type | Grouped Column |
| Data source | analytics_delivery_review_summary |
| X Axis | delivery_status |
| Y Axis | average_review_score |
| Aggregation | MEAN |
| Decimal places | 2 |
| Y Axis minimum | 0 |
| Y Axis maximum | 5 |
| Query | Not required |

#### Validated Results

| Delivery status | Exact value | Display value |
|---|---:|---:|
| On-Time Delivery | 4.2943 | 4.29 |
| Late Delivery | 2.5444 | 2.54 |

**Average review score gap:** 1.75 points.

Each reviewed order contributes once to the
group-level average review score.

Multiple reviews associated with an order are
averaged before group-level aggregation.

### 4.4 CH25 - Negative Review Rate by Delivery Status (%)

| Parameter | Configuration |
|---|---|
| Chart type | Grouped Column |
| Data source | analytics_delivery_review_summary |
| X Axis | delivery_status |
| Y Axis | negative_review_rate |
| Aggregation | MEAN |
| Decimal places | 2 |
| Y Axis minimum | 0 |
| Y Axis maximum | 100 |
| Suffix | % |
| Query | Not required |

#### Validated Results

| Delivery status | Exact value (%) | Display value (%) |
|---|---:|---:|
| On-Time Delivery | 9.1863 | 9.19 |
| Late Delivery | 54.5887 | 54.59 |

An order is classified as negatively reviewed when
its average review score is less than or equal to 2.

The denominator consists only of reviewed orders
within the respective delivery group.

The negative review rate is already expressed as
a percentage in the analytical collection.

## 5. Dashboard Layout

| Position | Chart |
|---|---|
| Row 1 - Left | CH22 - Total Merchandise Sales |
| Row 1 - Right | CH23 - Repeat Purchase Rate |
| Row 2 - Left | CH24 - Average Review Score by Delivery Status |
| Row 2 - Right | CH25 - Negative Review Rate by Delivery Status |

The first row presents executive business KPIs.

The second row presents integrated operational
and customer satisfaction comparisons.

## 6. Integrated Analytical Population

| Metric | On-Time Delivery | Late Delivery |
|---|---:|---:|
| Eligible delivered orders | 88743 | 7727 |
| Reviewed orders | 88262 | 7562 |
| Orders without reviews | 481 | 165 |
| Matched review records | 88754 | 7599 |
| Multiple-review orders | 488 | 37 |
| Negatively reviewed orders | 8108 | 4128 |

Total eligible delivered orders: 96470.

Total reviewed orders: 95824.

Total orders without reviews: 646.

Orders without matched reviews are excluded from
satisfaction calculations but retained for population
and coverage reporting.

## 7. Dashboard Validation

| Validation parameter | Result | Status |
|---|---|---|
| Merchandise sales reconciliation with BP01 | R$13221498.11 | Passed |
| Repeat purchase rate reconciliation with BP04 | 3.12% | Passed |
| On-time average review score | 4.29 | Passed |
| Late average review score | 2.54 | Passed |
| On-time negative review rate | 9.19% | Passed |
| Late negative review rate | 54.59% | Passed |
| Eligible order population reconciliation | 96470 | Passed |
| Delivery punctuality reconciliation with BP02 | 91.99% on-time | Passed |
| Dashboard layout | Four charts | Passed |

## 8. Integrated Business Findings

### 8.1 Commercial Performance

The marketplace generated R$13.22 million in
merchandise sales from delivered orders during
the historical observation period.

### 8.2 Customer Purchasing Behaviour

Only 3.12% of identified customers have multiple
recorded purchases, indicating an opportunity to
investigate customer retention initiatives.

### 8.3 Delivery Punctuality and Satisfaction

On-time deliveries have an average review score
of 4.29, compared with 2.54 for late deliveries.

The difference is approximately 1.75 points.

### 8.4 Negative Review Rate

Late deliveries have a negative review rate of
54.59%, compared with 9.19% for on-time deliveries.

The difference is approximately 45.40 percentage
points.

Late deliveries have approximately 5.94 times
the negative review rate of on-time deliveries.

### 8.5 Concentration of Customer Dissatisfaction

Late deliveries represent approximately 8.01%
of eligible delivered orders.

However, they account for approximately 33.74%
of negatively reviewed orders within the
integrated analytical population.

This identifies delivery punctuality as an
important area for operational investigation
and customer experience improvement.

## 9. Strategic Recommendations

- Prioritize improvements in delivery punctuality.
- Introduce proactive notifications for anticipated
  delivery delays.
- Establish service recovery initiatives for
  customers experiencing delayed deliveries.
- Monitor delivery punctuality and customer
  satisfaction as connected performance indicators.
- Investigate seller and logistics performance
  to identify potential sources of delivery delays.
- Develop and evaluate customer retention initiatives.
- Maintain an integrated executive performance
  dashboard for strategic decision-making.

## 10. Analytical Limitations

- The analysis uses historical data from 2016-2018.
- Merchandise sales exclude freight and do not
  represent corporate profit or net revenue.
- Repeat purchasing is measured using customer
  records across all order statuses.
- Orders without reviews are excluded from
  satisfaction calculations.
- Integrated satisfaction metrics are calculated
  at the order level, unlike the review-record-level
  metrics in BP03.
- Differences in review matching coverage may
  introduce selection bias.
- Observed associations do not establish causation.
- No direct relationship between delivery delays
  and repeat purchasing has been established.
- Detailed seller-level and geographic analyses
  were deferred under the accelerated project scope.

## 11. Analytical Reproducibility

The following files document the integrated
analytical implementation.

- [Feasibility Pipeline](../../analysis/BP05-integrated-performance/pipelines/delivery-review-feasibility.json)
- [Feasibility Results](../../analysis/BP05-integrated-performance/results/delivery-review-feasibility-results.json)
- [Materialization Pipeline](../../analysis/BP05-integrated-performance/pipelines/delivery-review-summary-materialization.json)
- [Validated Analytical Results](../../analysis/BP05-integrated-performance/results/delivery-review-summary-results.json)
- [Analytical Collections Documentation](../../documentation/analytical-collections.md)

## 12. Dashboard Screenshot

![BP05 Integrated Marketplace Performance Dashboard](screenshots/BP05-Dashboard.png)

## 13. Completion Status

- [x] Required analytical data sources configured
- [x] Integrated analytical collection materialized
- [x] Integrated analytical results validated
- [x] CH22 created and validated
- [x] CH23 created and validated
- [x] CH24 created and validated
- [x] CH25 created and validated
- [x] Dashboard layout finalized
- [x] Business findings documented
- [x] Strategic recommendations documented
- [x] Dashboard screenshot captured

**Final Status: Completed and Validated**
