# BP04 - Customer Purchasing Behaviour Dashboard

## 1. Business Objective

Analyze customer purchasing behaviour, repeat purchase
patterns, customer purchase frequency and marketplace
dependency on one-time customers.

The analysis aims to identify opportunities for
customer retention and repeat purchase improvement.

## 2. Dashboard Information

- Dashboard: BP04 - Customer Purchasing Behaviour
- Platform: MongoDB Atlas Charts
- Database: olist_ecommerce
- Data source: customers
- Dataset period: 2016-2018
- Total charts: 4
- Status: Completed

## 3. Analytical Population

| Parameter | Count |
|---|---:|
| Total customer records | 99441 |
| Unique customers | 96096 |
| One-time customers | 93099 |
| Repeat customers | 2997 |

The analysis uses customer_unique_id to identify
individual customers across multiple recorded purchases.

The customer_id field identifies an order-associated
customer record and is therefore not used as the
unique customer identifier.

### Customer Classification

| Customer Type | Definition |
|---|---|
| One-Time Customer | Exactly one recorded purchase |
| Repeat Customer | Two or more recorded purchases |

Customer records are used as a proxy for recorded
purchases across all order statuses.

## 4. Chart Configurations

### CH18 - Total Unique Customers

- Chart type: Number
- Data source: customers
- Field: customer_unique_id
- Aggregation: COUNT DISTINCT
- Additional filters: None
- Decimal places: 0
- Actual output: 96096

The metric measures the number of distinct customers
represented in the dataset.

### CH19 - Total Repeat Customers

- Chart type: Number
- Data source: customers
- Calculated field: repeat_customers
- Aggregation: SUM
- Decimal places: 0
- Actual output: 2997

Aggregation pipeline:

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
    "$match": {
      "purchase_count": {
        "$gte": 2
      }
    }
  },
  {
    "$count": "repeat_customers"
  }
]
```

Customer records are grouped by customer_unique_id.
Only customers with two or more recorded purchases
are retained and counted.

### CH20 - Repeat Purchase Rate (%)

- Chart type: Number
- Data source: customers
- Calculated field: repeat_customer
- Aggregation: MEAN
- Decimal places: 2
- Actual output: 3.12%

Aggregation pipeline:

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

Repeat customers receive a value of 100.
One-time customers receive a value of 0.

The mean of these values represents the percentage
of unique customers classified as repeat customers.

Formula:

Repeat Purchase Rate =
(Repeat Customers / Unique Customers) * 100

Calculation:

(2997 / 96096) * 100 = 3.12%

### CH21 - One-Time vs Repeat Customers

- Chart type: Donut
- Data source: customers
- Label: customer_type
- Arc: customer_count
- Aggregation: SUM
- Additional filters: None

Aggregation pipeline:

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
      "customer_type": {
        "$cond": [
          {
            "$gte": ["$purchase_count", 2]
          },
          "Repeat Customers",
          "One-Time Customers"
        ]
      }
    }
  },
  {
    "$group": {
      "_id": "$customer_type",
      "customer_count": {
        "$sum": 1
      }
    }
  },
  {
    "$project": {
      "_id": 0,
      "customer_type": "$_id",
      "customer_count": 1
    }
  }
]
```

Actual chart results:

| Customer Segment | Customer Count | Percentage |
|---|---:|---:|
| One-Time Customers | 93099 | 96.88% |
| Repeat Customers | 2997 | 3.12% |
| Total | 96096 | 100.00% |

## 5. Dashboard Layout

### Row 1 - Customer Purchasing KPIs

- CH18: Total Unique Customers
- CH19: Total Repeat Customers
- CH20: Repeat Purchase Rate

### Row 2 - Customer Segmentation

- CH21: One-Time vs Repeat Customers

## 6. Customer Segmentation Reconciliation

### Customer Count Reconciliation

93099 + 2997 = 96096

### Customer Percentage Reconciliation

96.88% + 3.12% = 100.00%

Both reconciliations passed successfully.

## 7. Additional Derived Business Metrics

| Business Metric | Result |
|---|---:|
| Total recorded purchases (proxy) | 99441 |
| Unique customers | 96096 |
| One-time customers | 93099 |
| Repeat customers | 2997 |
| Repeat purchase rate | 3.12% |
| One-time customer rate | 96.88% |
| Average recorded purchases per customer | 1.0348 |
| Recorded purchases beyond the first purchase | 3345 |
| Recorded purchases by repeat customers | 6342 |
| Average recorded purchases per repeat customer | 2.12 |
| Repeat customer share of recorded purchases | 6.38% |

### Calculation Methodology

Average recorded purchases per customer:

99441 / 96096 = 1.0348

Recorded purchases beyond the first purchase:

99441 - 96096 = 3345

Recorded purchases by repeat customers:

99441 - 93099 = 6342

Average recorded purchases per repeat customer:

6342 / 2997 = 2.12

Repeat customer share of recorded purchases:

(6342 / 99441) * 100 = 6.38%

These metrics are derived from the validated
customer population and segmentation results.

## 8. Dashboard Validation

| Validation Parameter | Result |
|---|---|
| Unique customer count | 96096 |
| Repeat customer count | 2997 |
| Repeat purchase rate | 3.12% |
| One-time customer count | 93099 |
| Customer count reconciliation | Passed |
| Customer percentage reconciliation | Passed |
| Customer segmentation chart | Validated |
| Dashboard layout | Completed |
| Dashboard screenshot | Captured |

Dashboard completion and validation have been
confirmed by the project implementer.

## 9. Preliminary Business Findings

- The marketplace recorded 96096 unique customers.
- Only 2997 customers made multiple recorded purchases.
- One-time customers accounted for 96.88% of customers.
- Repeat customers accounted for 3.12% of customers.
- Average recorded purchase frequency was approximately
  1.03 purchases per customer.
- Repeat customers accounted for 6.38% of all
  recorded purchases.
- The observed customer population was predominantly
  composed of one-time purchasers.
- Repeat purchasing represents an opportunity for
  further investigation and strategic improvement.

## 10. Preliminary Recommendations

- Introduce customer loyalty programmes.
- Develop targeted second-purchase incentives.
- Implement personalized product recommendations.
- Introduce post-purchase customer engagement campaigns.
- Investigate the purchasing behaviour of repeat customers.
- Explore cross-selling and complementary product offers.
- Monitor repeat purchase performance over time.
- Evaluate retention initiatives using customer cohorts.

These recommendations should be tested before
large-scale implementation.

## 11. Analytical Limitations

- The analysis represents historical marketplace activity
  during the available dataset observation period.
- Customer records are used as a proxy for purchases.
- All order statuses are included in the analysis.
- Delivered-order-only repeat purchase behaviour
  has not been separately calculated.
- Customers acquired near the end of the observation
  period have less opportunity to make repeat purchases.
- A one-time customer is not necessarily a lost customer.
- The repeat purchase rate is not a customer churn rate.
- The analysis does not establish the causes of
  limited repeat purchasing.
- Geographic and cohort-based retention analyses were
  deferred under the accelerated analytical scope.

## 12. Dashboard Screenshot

![BP04 Customer Purchasing Behaviour Dashboard](screenshots/BP04-Dashboard.png)

## 13. Completion Status

- [x] CH18 created and validated
- [x] CH19 created and validated
- [x] CH20 created and validated
- [x] CH21 created and validated
- [x] Customer count reconciliation completed
- [x] Customer percentage reconciliation completed
- [x] Additional purchasing metrics calculated
- [x] Dashboard layout finalized
- [x] Dashboard screenshot captured

Milestone 7D Status: Completed
