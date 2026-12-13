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
