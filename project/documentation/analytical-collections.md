# Analytical Collections Documentation

## 1. Overview

Analytical collections have been introduced to improve aggregation efficiency, reduce repeated cross-collection joins and support business analysis and dashboard development.

The eight original source collections remain unchanged.

## 2. Analytical Collection Summary

| Collection | Document Count | Status |
|---|---:|---|
| analytics_sales_base | 110,197 | Created and validated |
| analytics_sales_enriched | Pending | Planned |

## 3. Sales Base Analytical Collection

### 3.1 Collection Details

| Parameter | Description |
|---|---|
| Database | olist_ecommerce |
| Collection | analytics_sales_base |
| Source collections | order_items, orders |
| Materialization operator | $merge |
| Join field | order_id |
| Granularity | One document per delivered order-item record |
| Business key | order_id + order_item_id |
| Primary identifier | Original order-item _id |
| Order status filter | delivered |
| Implementation tool | MongoDB Compass |

### 3.2 Collection Structure

| Field | BSON Type (Expected from Source) | Description |
|---|---|---|
| _id | ObjectId | Original order-item document identifier |
| order_id | String | Order identifier |
| order_item_id | Int32 | Item sequence within an order |
| product_id | String | Product identifier |
| seller_id | String | Seller identifier |
| price | Decimal128 | Merchandise value in BRL |
| freight_value | Decimal128 | Freight value in BRL |
| shipping_limit_date | Date | Seller shipping deadline |
| customer_id | String | Order-associated customer identifier |
| order_status | String | Delivered order status |
| order_purchase_timestamp | Date | Order purchase timestamp |
| order_approved_at | Date | Order approval timestamp |
| order_delivered_carrier_date | Date | Carrier handover timestamp |
| order_delivered_customer_date | Date | Actual customer delivery timestamp |
| order_estimated_delivery_date | Date | Estimated delivery date |

Optional timestamps may be absent, consistent with the original source data.

### 3.3 Validation Results

| Validation Metric | Expected | Actual | Status |
|---|---:|---:|---|
| Total documents | 110197 | 110197 | Passed |
| Distinct order-item combinations | 110197 | 110197 | Passed |
| Distinct orders | 96478 | 96478 | Passed |
| Duplicate records | 0 | 0 | Passed |
| Merchandise sales (BRL) | 13221498.11 | 13221498.11 | Passed |
| Freight value (BRL) | 2198275.64 | 2198275.64 | Passed |
| Combined value (BRL) | 15419773.75 | 15419773.75 | Passed |
| Average order value (BRL) | 137.04 | 137.04 | Passed |
| Non-delivered records | 0 | 0 | Passed |
| Invalid purchase timestamp types | 0 | 0 | Passed |

### 3.4 Validation Findings

- All ten validation metrics match the expected benchmarks.
- No duplicate order-item business keys were detected.
- Merchandise and freight values reconcile exactly with previously verified sales KPIs.
- All analytical records belong to delivered orders.
- All purchase timestamps have the expected BSON Date type.
- The collection is approved for subsequent product category enrichment.

### 3.5 Reproducibility

- [Materialization Pipeline](../analysis/BP01-sales-performance/pipelines/sales-base-materialization.json)
- [Validation Pipeline](../analysis/BP01-sales-performance/pipelines/sales-base-validation.json)
- [Validation Results](../analysis/BP01-sales-performance/results/sales-base-validation-results.json)

### 3.6 Limitations

Aggregate reconciliation does not constitute individual field-level reconciliation against the source collections.

The collection contains delivered orders only and must not be used to calculate cancellation rates or overall order-status distributions.

Order-level metrics must account for repeated order identifiers across multiple item records.

Delivery-related analyses must separately validate the availability and chronological consistency of relevant timestamps.

The collection is a materialized analytical snapshot and does not automatically reflect subsequent source changes. Rerunning the merge replaces matching records but does not automatically remove obsolete records.

## 4. Implementation Status

- [x] Approve revised analytical methodology.
- [x] Create sales base analytical collection.
- [x] Validate sales base analytical collection.
- [ ] Create enriched sales analytical collection.
- [ ] Validate enriched sales analytical collection.
- [ ] Execute consolidated product category analysis.
- [ ] Document final business findings and recommendations.

## 5. Category Summary Analytical Collection

### 5.1 Collection Overview

| Parameter | Description |
|---|---|
| Collection name | analytics_category_summary |
| Source collections | products, analytics_sales_base, product_category_translation |
| Granularity | One document per processed product category |
| Primary identifier | Original Portuguese category name |
| Materialization operator | $merge |
| Implementation status | Partially implemented |
| Initial documents | 3 |

### 5.2 Category Group C01

The initial multi-category materialization was successfully executed for the following categories:

- beleza_saude (health_beauty)
- brinquedos (toys)
- perfumaria (perfumery)

### 5.3 Consolidated C01 Results

| Metric | Actual result |
|---|---:|
| Categories processed | 3 |
| Merchandise sales (BRL) | 2,094,562.85 |
| Freight value (BRL) | 307,759.37 |
| Items sold | 16,835 |
| Category-order combinations | 15,537 |
| Merchandise sales coverage | 15.84% |
| Item volume coverage | 15.28% |

### 5.4 Control Category Validation

All six numerical metrics for health_beauty matched the previously executed single-category diagnostic.

This establishes reproducibility of the control category results under the multi-category materialization methodology.

### 5.5 Implementation Limitations

- The collection currently contains only three processed categories.
- Full dataset reconciliation remains pending.
- Missing categories and unmatched products require separate assessment.
- Category-order counts are not additive across categories.
- The proposed analytics_sales_enriched collection has been discontinued due to resource limitations.
- The category summary represents a materialized analytical snapshot and does not automatically refresh when source records change.

### 5.6 Reproducibility

- Pipeline: [category-summary-c01.json](../analysis/BP01-sales-performance/pipelines/category-summary-c01.json)
- Results: [category-summary-c01-results.json](../analysis/BP01-sales-performance/results/category-summary-c01-results.json)

### 5.7 Implementation Status

- [x] Single-category diagnostic
- [x] Multi-category materialization feasibility test
- [x] Initial category summary collection creation
- [x] Control category reconciliation
- [ ] Remaining category materialization
- [ ] Missing-category and unmatched-product assessment
- [ ] Consolidated financial and item-count reconciliation
- [ ] Final analytical collection approval

## 7. Integrated Delivery and Customer Satisfaction Analytical Collection

### 7.1 Collection Overview

| Parameter | Description |
|---|---|
| Collection name | analytics_delivery_review_summary |
| Database | olist_ecommerce |
| Business problem | BP05 - Integrated Marketplace Performance |
| Starting collection | orders |
| Joined collection | order_reviews |
| Joining field | order_id |
| Analytical granularity | Delivery status |
| Total documents | 2 |
| Implementation status | Completed and validated |

### 7.2 Analytical Methodology

The analytical collection integrates delivery punctuality
and customer satisfaction using the common order_id field.

Only delivered orders with valid actual and estimated
delivery timestamps are included.

Delivery punctuality is classified using UTC calendar
dates, consistent with the BP02 dashboard methodology.

Multiple reviews associated with an individual order
are averaged before calculating group-level satisfaction
metrics.

Orders without reviews are retained for population
and coverage reporting but excluded from satisfaction
calculations.

An order is classified as negatively reviewed when
its average review score is less than or equal to 2.

### 7.3 Analytical Fields

| Field | Description |
|---|---|
| _id | Unique delivery status identifier |
| delivery_status | On-time or late delivery |
| total_orders | Eligible delivered orders |
| reviewed_orders | Orders with matched reviews |
| orders_without_reviews | Orders without matched reviews |
| total_review_records | Total associated review records |
| multiple_review_orders | Orders with multiple reviews |
| average_review_score | Mean order-level review score |
| negative_reviewed_orders | Orders with average score of 2 or below |
| review_matching_coverage | Percentage of orders with reviews |
| negative_review_rate | Percentage of reviewed orders classified as negative |

### 7.4 Consolidated Analytical Results

| Metric | On-Time Delivery | Late Delivery |
|---|---:|---:|
| Total orders | 88743 | 7727 |
| Reviewed orders | 88262 | 7562 |
| Orders without reviews | 481 | 165 |
| Total review records | 88754 | 7599 |
| Multiple-review orders | 488 | 37 |
| Negatively reviewed orders | 8108 | 4128 |
| Average review score | 4.2943 | 2.5444 |
| Review matching coverage (%) | 99.4580 | 97.8646 |
| Negative review rate (%) | 9.1863 | 54.5887 |

### 7.5 Analytical Reconciliation

| Validation metric | Result |
|---|---:|
| Total analytical documents | 2 |
| Total eligible delivered orders | 96470 |
| Total reviewed orders | 95824 |
| Total orders without reviews | 646 |
| Total matched review records | 96353 |
| Multiple-review orders | 525 |
| Negatively reviewed orders | 12236 |
| Overall review matching coverage (%) | 99.3304 |
| On-time delivery rate (%) | 91.99 |
| Late delivery rate (%) | 8.01 |
| Order count reconciliation difference | 0 |

The eligible order population and delivery punctuality
rates reconcile with the previously validated BP02
dashboard results.

### 7.6 Integrated Business Findings

- On-time deliveries have an average review score of 4.29.
- Late deliveries have an average review score of 2.54.
- The average review score gap is approximately 1.75 points.
- Late deliveries have a negative review rate approximately
  5.94 times that of on-time deliveries.
- The negative review rate difference is approximately
  45.40 percentage points.
- Late deliveries represent 8.01% of eligible delivered
  orders but account for 33.74% of negatively reviewed
  orders within the integrated analytical population.

### 7.7 Reproducibility

The analytical collection can be reproduced by executing
the documented materialization pipeline under the orders
collection in MongoDB Compass.

- [Feasibility Pipeline](../analysis/BP05-integrated-performance/pipelines/delivery-review-feasibility.json)
- [Feasibility Results](../analysis/BP05-integrated-performance/results/delivery-review-feasibility-results.json)
- [Materialization Pipeline](../analysis/BP05-integrated-performance/pipelines/delivery-review-summary-materialization.json)
- [Validated Analytical Results](../analysis/BP05-integrated-performance/results/delivery-review-summary-results.json)

### 7.8 Analytical Limitations

- The analysis represents historical marketplace data.
- Orders without reviews are excluded from satisfaction metrics.
- Satisfaction metrics are calculated at the order level,
  unlike the review-record-level metrics used in BP03.
- Differences in review matching coverage may introduce bias.
- Observed relationships do not establish causation.
- No direct relationship between delivery punctuality and
  repeat purchasing behaviour has been established.

### 7.9 Implementation Status

- [x] Required indexes verified
- [x] Cross-collection feasibility test completed
- [x] Full-dataset analytical materialization completed
- [x] Analytical summary collection created
- [x] Population reconciliation completed
- [x] Review matching coverage validated
- [x] Delivery punctuality metrics reconciled
- [x] Integrated business findings documented
- [x] Analytical collection approved for Atlas Charts

**Final Status: Completed and Validated**
