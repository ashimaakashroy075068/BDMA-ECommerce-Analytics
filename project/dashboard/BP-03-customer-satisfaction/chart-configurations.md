# BP03 - Customer Satisfaction Dashboard

## 1. Business Objective

Evaluate customer satisfaction through review scores,
positive and negative feedback, rating distributions
and historical satisfaction trends across the Olist
Brazilian E-Commerce Marketplace.

## 2. Dashboard Information

- Dashboard: BP03 - Customer Satisfaction
- Platform: MongoDB Atlas Charts
- Database: olist_ecommerce
- Data source: order_reviews
- Dataset period: 2016-2018
- Total charts: 5
- Status: Completed

## 3. Analytical Population

| Parameter | Count |
|---|---:|
| Total review records | 99224 |
| Valid review scores | 99224 |
| Invalid review scores | 0 |
| Positive reviews | 76470 |
| Neutral reviews | 8179 |
| Negative reviews | 14575 |

The analytical unit is an individual review record,
rather than a distinct customer or order.

Multiple reviews associated with the same order
are retained according to the validated composite
business key.

### Satisfaction Classification

| Review Score | Classification |
|---|---|
| 1-2 | Negative |
| 3 | Neutral |
| 4-5 | Positive |

## 4. Chart Configurations

### CH13 - Average Customer Review Score

- Chart type: Number
- Data source: order_reviews
- Field: review_score
- Aggregation: MEAN
- Additional filters: None
- Decimal places: 2
- Actual output: 4.09 out of 5

Previously validated average review score:

4.08642062404257

The displayed value is rounded to two decimal places.

### CH14 - Positive Review Rate (%)

- Chart type: Number
- Data source: order_reviews
- Calculated field: positive_review
- Aggregation: MEAN
- Decimal places: 2
- Actual output: 77.07%

Aggregation pipeline:

```json
[
  {
    "$project": {
      "_id": 0,
      "positive_review": {
        "$cond": [
          {
            "$gte": ["$review_score", 4]
          },
          100,
          0
        ]
      }
    }
  }
]
```

Reviews with scores of 4 or 5 receive a value
of 100. All remaining reviews receive a value of 0.

Formula:

Positive Review Rate =
(Positive Reviews / Total Valid Reviews) * 100

Calculation:

(76470 / 99224) * 100 = 77.07%

### CH15 - Negative Review Rate (%)

- Chart type: Number
- Data source: order_reviews
- Calculated field: negative_review
- Aggregation: MEAN
- Decimal places: 2
- Actual output: 14.69%

Aggregation pipeline:

```json
[
  {
    "$project": {
      "_id": 0,
      "negative_review": {
        "$cond": [
          {
            "$lte": ["$review_score", 2]
          },
          100,
          0
        ]
      }
    }
  }
]
```

Reviews with scores of 1 or 2 receive a value
of 100. All remaining reviews receive a value of 0.

Formula:

Negative Review Rate =
(Negative Reviews / Total Valid Reviews) * 100

Calculation:

(14575 / 99224) * 100 = 14.69%

### CH16 - Customer Review Score Distribution

- Chart type: Column
- Data source: order_reviews
- X-axis: review_score
- Y-axis: review_id
- Aggregation: COUNT
- Sort order: Ascending by review score
- Additional filters: None

Previously validated review score distribution:

| Review Score | Review Count | Percentage |
|---:|---:|---:|
| 1 | 11424 | 11.51% |
| 2 | 3151 | 3.18% |
| 3 | 8179 | 8.24% |
| 4 | 19142 | 19.29% |
| 5 | 57328 | 57.77% |
| Total | 99224 | 100.00% |

Individual percentages may differ from the total
due to rounding.

Ordinary COUNT is used because the analytical
population consists of individual review records.

### CH17 - Monthly Average Customer Review Score

- Chart type: Line
- Data source: order_reviews
- X-axis: review_creation_date
- Date binning: Month and Year
- Y-axis: review_score
- Aggregation: MEAN
- Sort order: Chronological ascending
- Additional filters: None

Reviews are grouped by review creation month,
rather than order purchase month or review
answer timestamp.

Monthly average review scores must remain
within the valid rating range of 1 to 5.

Exact monthly results have not been separately
exported and are available in the Atlas dashboard.

## 5. Dashboard Layout

### Row 1 - Customer Satisfaction Indicators

- CH13: Average Customer Review Score
- CH14: Positive Review Rate
- CH15: Negative Review Rate

### Row 2 - Customer Satisfaction Analysis

- CH16: Customer Review Score Distribution
- CH17: Monthly Average Customer Review Score

## 6. Satisfaction Reconciliation

| Satisfaction Group | Review Count | Percentage |
|---|---:|---:|
| Positive | 76470 | 77.07% |
| Neutral | 8179 | 8.24% |
| Negative | 14575 | 14.69% |
| Total | 99224 | 100.00% |

Reconciliation:

76470 + 8179 + 14575 = 99224

77.07% + 8.24% + 14.69% = 100.00%

The neutral review rate is derived from the
previously validated review score distribution.

## 7. Dashboard Validation

| Validation Parameter | Result |
|---|---|
| Average review score | 4.09 |
| Positive review rate | 77.07% |
| Negative review rate | 14.69% |
| Review count reconciliation | Passed |
| Satisfaction percentage reconciliation | Passed |
| Review score distribution | Validated |
| Monthly satisfaction trend | Validated |
| Dashboard layout | Completed |
| Dashboard screenshot | Captured |

Dashboard completion and validation have been
confirmed by the project implementer.

## 8. Preliminary Business Findings

- The average customer review score was 4.09 out of 5.
- Positive reviews accounted for 77.07% of all reviews.
- Negative reviews accounted for 14.69% of all reviews.
- Neutral reviews accounted for 8.24% of all reviews.
- Five-star reviews represented approximately 57.77%
  of all review records.
- A total of 11424 reviews received a one-star rating.
- The review distribution indicates generally positive
  satisfaction alongside opportunities for improvement.

## 9. Preliminary Recommendations

- Investigate the underlying causes of negative reviews.
- Prioritize service recovery for one-star complaints.
- Maintain successful customer experience practices.
- Monitor monthly changes in customer satisfaction.
- Investigate the relationship between delivery
  punctuality and customer satisfaction.
- Establish measurable customer satisfaction targets.

## 10. Analytical Limitations

- The dataset represents historical marketplace activity.
- Review records do not represent distinct customers.
- Multiple reviews may be associated with one order.
- Missing review comments are not interpreted as
  negative customer feedback.
- Review creation month differs from purchase month.
- Category-level and geographic satisfaction analyses
  were deferred under the accelerated analytical scope.
- Delivery-related satisfaction analysis remains
  pending further analytical feasibility assessment.
- Review scores alone do not establish the causes
  of customer satisfaction or dissatisfaction.

## 11. Dashboard Screenshot

![BP03 Customer Satisfaction Dashboard](screenshots/BP03-Dashboard.png)

## 12. Completion Status

- [x] CH13 created and validated
- [x] CH14 created and validated
- [x] CH15 created and validated
- [x] CH16 created and validated
- [x] CH17 created and validated
- [x] Satisfaction reconciliation completed
- [x] Dashboard layout finalized
- [x] Dashboard screenshot captured

Milestone 7C Status: Completed
