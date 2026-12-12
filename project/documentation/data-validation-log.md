# Data Validation Log

## 1. Overview

This document maintains a record of the data validation procedures, aggregation pipelines, findings and corrective actions performed during the BDMA E-Commerce Analytics project.

**Database:** `olist_ecommerce`

**Database Platform:** MongoDB Atlas

**Validation Tool:** MongoDB Compass

**Source Dataset:** Olist Brazilian E-Commerce Public Dataset

**Total Collections:** 8

**Total Imported Documents:** 550,759

## 2. Validation Objectives

- Verify stored BSON data types.
- Identify missing values.
- Detect duplicate records.
- Validate business key uniqueness.
- Assess numerical ranges and categorical values.
- Validate timestamp consistency.
- Assess cross-collection relationships.
- Verify product category translation coverage.
- Perform financial reconciliation.
- Document data-quality findings and corrective actions.

## 3. Comprehensive BSON Data Type Validation

### 3.1 Validation Methodology

MongoDB aggregation pipelines are used to identify the actual stored BSON data types of source fields.

The validation pipeline consists of three stages:

| Stage | Operator | Purpose |
|---|---|---|
| 1 | $project and $type | Identify stored BSON data types |
| 2 | $group and $sum | Group identical data type combinations and count documents |
| 3 | $sort | Arrange results by document count in descending order |

The MongoDB system variable `$$ROOT` is used to group documents based on their complete projected data type combinations.

The original MongoDB-generated `_id` field is excluded from the projection to prevent unique document identifiers from interfering with grouping.

All validation pipelines are read-only and do not modify the original collection documents.

### 3.2 Collection-wise Validation Status

| Collection | Document Count | BSON Validation Status |
|---|---:|---|
| orders | 99,441 | Executed — results under review |
| customers | 99,441 | Pending |
| order_items | 112,650 | Pending |
| products | 32,951 | Pending |
| sellers | 3,095 | Pending |
| order_payments | 103,886 | Pending |
| order_reviews | 99,224 | Pending |
| product_category_translation | 71 | Pending |

### 3.3 Orders Collection

#### 3.3.1 Validation Details

- Collection: `orders`
- Expected Document Count: 99,441
- Source Fields Assessed: 8
- Validation Method: MongoDB Aggregation Pipeline
- Execution Tool: MongoDB Compass
- Pipeline Execution Status: Completed
- Validation Result Assessment: In Progress

**Aggregation Pipeline:** [orders.json](../validation/bson-types/orders.json)

#### 3.3.2 Expected BSON Data Types

| Field Name | Expected BSON Type |
|---|---|
| order_id | String |
| customer_id | String |
| order_status | String |
| order_purchase_timestamp | Date |
| order_approved_at | Date |
| order_delivered_carrier_date | Date |
| order_delivered_customer_date | Date |
| order_estimated_delivery_date | Date |

#### 3.3.3 Preliminary Observations

The aggregation pipeline successfully grouped documents according to their stored BSON data type combinations.

Preliminary inspection identified a group of documents containing the expected BSON data types across all eight source fields.

An additional group containing 1,183 documents was identified where the actual customer delivery date field was missing.

Missing delivery dates do not necessarily indicate incorrect BSON data types, as certain orders may not have been successfully delivered.

The complete aggregation output must be reconciled against the collection document count before concluding the validation.

#### 3.3.4 Corrective Actions

No corrective actions have been performed.

Missing values and unexpected data types will be investigated before any data-cleaning decisions are made.

#### 3.3.5 Validation Status

Pipeline execution completed. Consolidated result assessment pending.
