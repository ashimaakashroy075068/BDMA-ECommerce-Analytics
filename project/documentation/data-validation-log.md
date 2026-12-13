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
| orders | 99,441 | Passed with missing values |
| customers | 99,441 | Passed |
| order_items | 112,650 | Passed |
| products | 32,951 | Passed with missing values |
| sellers | 3,095 | Passed |
| order_payments | 103,886 | Passed |
| order_reviews | 99,224 | Passed with optional missing values |
| product_category_translation | 71 | Passed |
| **Total** | **550,759** | **All collections assessed** |

### 3.3 Orders Collection

#### 3.3.1 Validation Details

- Collection: `orders`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Source Fields Assessed: 8
- Distinct BSON Type Combinations: 6
- Validation Method: MongoDB Aggregation Pipeline
- Execution Tool: MongoDB Compass
- Pipeline Execution Status: Completed
- Validation Status: Passed with missing values

**Aggregation Pipeline:** [orders.json](../validation/bson-types/orders.json)

**Aggregation Results:** [orders-results.json](../validation/bson-types/orders-results.json)

#### 3.3.2 Validation Procedure

The following aggregation stages were executed:

1. `$project` was used with `$type` to identify the actual stored BSON data types of all eight source fields.
2. The original MongoDB-generated `_id` field was excluded from the projection.
3. `$group` was used with the `$$ROOT` system variable to group documents containing identical BSON data type combinations.
4. `$sum` was used to count documents belonging to each group.
5. `$sort` was used to arrange the groups in descending order of document count.
6. The complete aggregation output was exported in JSON format.
7. The document counts were reconciled against the total collection document count.

#### 3.3.3 BSON Data Type Combination Results

The following six combinations were identified. The other five source fields contained their expected BSON types in every group.

| Group | Approval Date Type | Carrier Date Type | Customer Delivery Date Type | Document Count |
|---|---|---|---|---:|
| 1 | date | date | date | 96,461 |
| 2 | date | missing | missing | 1,636 |
| 3 | date | date | missing | 1,183 |
| 4 | missing | missing | missing | 146 |
| 5 | missing | date | date | 14 |
| 6 | date | missing | date | 1 |
| **Total** | | | | **99,441** |

The consolidated aggregation document count matches the imported collection document count.

#### 3.3.4 Field-wise Validation Results

| Field Name | Expected BSON Type | Expected Type Count | Missing Count | Unexpected Type Count |
|---|---|---:|---:|---:|
| order_id | String | 99,441 | 0 | 0 |
| customer_id | String | 99,441 | 0 | 0 |
| order_status | String | 99,441 | 0 | 0 |
| order_purchase_timestamp | Date | 99,441 | 0 | 0 |
| order_approved_at | Date | 99,281 | 160 | 0 |
| order_delivered_carrier_date | Date | 97,658 | 1,783 | 0 |
| order_delivered_customer_date | Date | 96,476 | 2,965 | 0 |
| order_estimated_delivery_date | Date | 99,441 | 0 | 0 |

No explicit null values were identified in the aggregation results.

All populated source fields contain their expected BSON data types.

#### 3.3.5 Missing Value Summary

| Field Name | Missing Documents | Missing Percentage |
|---|---:|---:|
| order_approved_at | 160 | 0.16% |
| order_delivered_carrier_date | 1,783 | 1.79% |
| order_delivered_customer_date | 2,965 | 2.98% |

A total of 2,980 documents contain at least one missing source field, representing approximately 3.00% of the collection.

Missing field counts overlap because individual documents may contain multiple missing timestamp fields.

#### 3.3.6 Consolidated Validation Summary

| Validation Metric | Result |
|---|---:|
| Total Documents | 99,441 |
| Validated Documents | 99,441 |
| Validation Coverage | 100% |
| Source Fields Assessed | 8 |
| Distinct BSON Type Combinations | 6 |
| Fully Populated Documents | 96,461 |
| Fully Populated Document Percentage | 97.00% |
| Documents with Missing Fields | 2,980 |
| Documents with Missing Fields Percentage | 3.00% |
| Documents with Unexpected BSON Types | 0 |

#### 3.3.7 Data Quality Observations

- All eight original source fields contain their expected BSON data types wherever populated.
- Five source fields are present with their expected BSON types in every document.
- Missing values were identified in three order-processing and delivery-related timestamp fields.
- Fourteen documents contain carrier and customer delivery timestamps but do not contain an order approval timestamp.
- One document contains a customer delivery timestamp but does not contain a carrier handover timestamp.
- These observations require further investigation during missing value and timestamp consistency validation.
- Missing timestamps do not necessarily indicate incorrect BSON data types or operational failures.

#### 3.3.8 Business Implications

Delivery duration and delivery delay calculations must use eligible orders with valid required timestamps.

Missing delivery timestamps must not be replaced with zero, arbitrary dates or estimated delivery dates.

The identified missing timestamp combinations are particularly relevant to BP02 — Delivery and Operational Efficiency and BP05 — Integrated Marketplace Performance.

The business reasons behind missing timestamps will be investigated in subsequent validation milestones.

#### 3.3.9 Corrective Actions

No corrective data type conversions are required based on the source-field BSON validation results.

No documents have been modified or deleted.

Missing timestamp fields will be investigated separately before determining analytical eligibility and data-cleaning requirements.

#### 3.3.10 Validation Limitations

The validation covers the eight original source fields. The MongoDB-generated `_id` field was excluded from the assessment.

Correct BSON data types do not establish business key uniqueness, valid numerical ranges, timestamp consistency or cross-collection referential integrity.

These data-quality dimensions will be assessed during subsequent milestones.

#### 3.3.11 Final Validation Status

**Status: Passed with missing values**

**Milestone 5B.1: Completed**

All 99,441 documents have been accounted for. No unexpected BSON data types were identified across the eight original source fields.

The orders collection has successfully completed source-field BSON data type validation. Further data-quality assessments remain pending.

### 3.4 Customers Collection

#### 3.4.1 Validation Details

- Collection: `customers`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Source Fields Assessed: 5
- Distinct BSON Type Combinations: 1
- Validation Method: MongoDB Aggregation Pipeline
- Execution Tool: MongoDB Compass
- Pipeline Execution Status: Completed
- Validation Status: Passed

**Aggregation Pipeline:** [customers.json](../validation/bson-types/customers.json)

**Aggregation Results:** [customers-results.json](../validation/bson-types/customers-results.json)

#### 3.4.2 Validation Procedure

The aggregation pipeline used `$project` and `$type` to identify stored BSON data types across all five original source fields.

The `$group` stage used `$$ROOT` to group identical BSON type combinations, while `$sum` counted documents within each group. The results were sorted using `$sort` and exported in JSON format.

The MongoDB-generated `_id` field was excluded from the assessment.

#### 3.4.3 BSON Data Type Combination Results

| Group | customer_id | customer_unique_id | customer_zip_code_prefix | customer_city | customer_state | Document Count |
|---|---|---|---|---|---|---:|
| 1 | string | string | string | string | string | 99,441 |

Only one BSON data type combination was identified.

The aggregation document count matches the imported collection document count.

#### 3.4.4 Field-wise Validation Results

| Field Name | Expected BSON Type | Expected Type Count | Missing Count | Unexpected Type Count |
|---|---|---:|---:|---:|
| customer_id | String | 99,441 | 0 | 0 |
| customer_unique_id | String | 99,441 | 0 | 0 |
| customer_zip_code_prefix | String | 99,441 | 0 | 0 |
| customer_city | String | 99,441 | 0 | 0 |
| customer_state | String | 99,441 | 0 | 0 |

#### 3.4.5 Consolidated Validation Summary

| Validation Metric | Result |
|---|---:|
| Total Documents | 99,441 |
| Validated Documents | 99,441 |
| Validation Coverage | 100% |
| Source Fields Assessed | 5 |
| Distinct BSON Type Combinations | 1 |
| Documents with All Expected BSON Types | 99,441 |
| Documents with Missing Fields | 0 |
| Documents with Unexpected BSON Types | 0 |
| Documents with Explicit Null Values | 0 |

#### 3.4.6 Data Quality Observations

- All five original source fields contain their expected BSON data types.
- No missing fields or explicit null values were identified.
- No unexpected BSON data types were identified.
- Customer identifiers and geographical attributes are consistently stored as strings.
- ZIP code prefixes are stored as strings, allowing leading zeros to be preserved where present.

#### 3.4.7 Business Implications

The consistent BSON data types support subsequent customer segmentation, geographical analysis and cross-collection joins.

The `customer_unique_id` field will be used to identify distinct customers and assess repeat purchasing behaviour under BP04 — Customer Purchasing and Retention Behaviour.

The `customer_id` field will be used to establish the logical relationship between the customers and orders collections.

Customer city and state attributes will support geographical analysis across the approved business problem statements.

#### 3.4.8 Corrective Actions

No corrective BSON data type conversions are required.

No documents have been modified or deleted.

#### 3.4.9 Validation Limitations

Correct BSON data types do not establish that customer identifiers are unique, geographical values are valid or collection relationships are complete.

Empty strings, duplicate identifiers, categorical validity and cross-collection relationships will be assessed during subsequent validation milestones.

#### 3.4.10 Final Validation Status

**Status: Passed**

**Milestone 5B.2: Completed**

All 99,441 documents have been accounted for. All five original source fields contain their expected BSON data types, with no missing fields or unexpected BSON types identified.

### 3.5 Order Items Collection

#### 3.5.1 Validation Details

- Collection: `order_items`
- Expected Document Count: 112,650
- Validated Document Count: 112,650
- Validation Coverage: 100%
- Source Fields Assessed: 7
- Distinct BSON Type Combinations: 1
- Validation Method: MongoDB Aggregation Pipeline
- Execution Tool: MongoDB Compass
- Pipeline Execution Status: Completed
- Validation Status: Passed

**Aggregation Pipeline:** [order_items.json](../validation/bson-types/order_items.json)

**Aggregation Results:** [order_items-results.json](../validation/bson-types/order_items-results.json)

#### 3.5.2 Validation Procedure

The aggregation pipeline used `$project` and `$type` to identify stored BSON data types across all seven original source fields.

The `$group` stage used `$$ROOT` to group identical BSON type combinations, while `$sum` counted documents within each group. The results were sorted using `$sort` and exported in JSON format.

The MongoDB-generated `_id` field was excluded from the assessment.

#### 3.5.3 BSON Data Type Combination Results

| Group | order_id | order_item_id | product_id | seller_id | shipping_limit_date | price | freight_value | Document Count |
|---|---|---|---|---|---|---|---|---:|
| 1 | string | int | string | string | date | decimal | decimal | 112,650 |

Only one BSON data type combination was identified.

The aggregation document count matches the imported collection document count.

#### 3.5.4 Field-wise Validation Results

| Field Name | Expected BSON Type | Expected Type Count | Missing Count | Unexpected Type Count |
|---|---|---:|---:|---:|
| order_id | String | 112,650 | 0 | 0 |
| order_item_id | Int32 | 112,650 | 0 | 0 |
| product_id | String | 112,650 | 0 | 0 |
| seller_id | String | 112,650 | 0 | 0 |
| shipping_limit_date | Date | 112,650 | 0 | 0 |
| price | Decimal128 | 112,650 | 0 | 0 |
| freight_value | Decimal128 | 112,650 | 0 | 0 |

#### 3.5.5 Consolidated Validation Summary

| Validation Metric | Result |
|---|---:|
| Total Documents | 112,650 |
| Validated Documents | 112,650 |
| Validation Coverage | 100% |
| Source Fields Assessed | 7 |
| Distinct BSON Type Combinations | 1 |
| Documents with All Expected BSON Types | 112,650 |
| Documents with Missing Fields | 0 |
| Documents with Unexpected BSON Types | 0 |
| Documents with Explicit Null Values | 0 |

#### 3.5.6 Data Quality Observations

- All seven original source fields contain their expected BSON data types.
- No missing fields, explicit null values or unexpected BSON types were identified.
- Order, product and seller identifiers are consistently stored as strings.
- The order item sequence identifier is consistently stored as Int32.
- Shipping deadline timestamps are consistently stored as BSON Date.
- Both monetary fields, `price` and `freight_value`, are consistently stored as Decimal128.

#### 3.5.7 Business Implications

The consistent Decimal128 representation of monetary values supports precise decimal calculations for merchandise sales, freight charges and financial reconciliation.

The `price` field represents merchandise value, while `freight_value` represents freight charges. These metrics will be analysed separately where appropriate.

Consistent identifier data types support logical joins with the orders, products and sellers collections.

The validation findings support the following business problem statements:

- BP01 — Sales and Product Performance
- BP02 — Delivery and Operational Efficiency
- BP03 — Customer Satisfaction and Reviews
- BP05 — Integrated Marketplace Performance and Strategic Recommendations

#### 3.5.8 Corrective Actions

No corrective BSON data type conversions are required.

No documents have been modified or deleted.

#### 3.5.9 Validation Limitations

Correct BSON data types do not establish the validity of monetary amounts, shipping deadlines or business identifiers.

The uniqueness of the composite business key consisting of `order_id` and `order_item_id` remains to be validated.

Numerical ranges, empty strings, duplicate records, timestamp consistency and cross-collection relationships will be assessed during subsequent validation milestones.

#### 3.5.10 Final Validation Status

**Status: Passed**

**Milestone 5B.3: Completed**

All 112,650 documents have been accounted for. All seven original source fields contain their expected BSON data types, with no missing fields or unexpected BSON types identified.

### 3.6 Products Collection

#### 3.6.1 Validation Details

- Collection: `products`
- Expected Document Count: 32,951
- Validated Document Count: 32,951
- Validation Coverage: 100%
- Source Fields Assessed: 9
- Distinct BSON Type Combinations: 4
- Validation Method: MongoDB Aggregation Pipeline
- Execution Tool: MongoDB Compass
- Pipeline Execution Status: Completed
- Validation Status: Passed with missing values

**Aggregation Pipeline:** [products.json](../validation/bson-types/products.json)

**Aggregation Results:** [products-results.json](../validation/bson-types/products-results.json)

#### 3.6.2 Validation Procedure

The aggregation pipeline used `$project` and `$type` to identify stored BSON data types across all nine original source fields.

The `$group` stage used `$$ROOT` to group identical BSON type combinations, while `$sum` counted documents within each group. The results were sorted using `$sort` and exported in JSON format.

The MongoDB-generated `_id` field was excluded from the assessment.

#### 3.6.3 BSON Data Type Combination Results

| Group | Product ID | Category | Name, Description and Photos | Weight and Dimensions | Document Count |
|---|---|---|---|---|---:|
| 1 | string | string | int | int | 32,340 |
| 2 | string | missing | missing | int | 609 |
| 3 | string | string | int | missing | 1 |
| 4 | string | missing | missing | missing | 1 |
| **Total** | | | | | **32,951** |

The aggregation document count matches the imported collection document count.

#### 3.6.4 Field-wise Validation Results

| Field Name | Confirmed BSON Type | Expected Type Count | Missing Count | Unexpected Type Count |
|---|---|---:|---:|---:|
| product_id | String | 32,951 | 0 | 0 |
| product_category_name | String | 32,341 | 610 | 0 |
| product_name_lenght | Int32 | 32,341 | 610 | 0 |
| product_description_lenght | Int32 | 32,341 | 610 | 0 |
| product_photos_qty | Int32 | 32,341 | 610 | 0 |
| product_weight_g | Int32 | 32,949 | 2 | 0 |
| product_length_cm | Int32 | 32,949 | 2 | 0 |
| product_height_cm | Int32 | 32,949 | 2 | 0 |
| product_width_cm | Int32 | 32,949 | 2 | 0 |

#### 3.6.5 Missing Value Summary

| Field Name | Missing Documents | Missing Percentage |
|---|---:|---:|
| product_category_name | 610 | 1.85% |
| product_name_lenght | 610 | 1.85% |
| product_description_lenght | 610 | 1.85% |
| product_photos_qty | 610 | 1.85% |
| product_weight_g | 2 | 0.006% |
| product_length_cm | 2 | 0.006% |
| product_height_cm | 2 | 0.006% |
| product_width_cm | 2 | 0.006% |

A total of 611 documents contain at least one missing source field. Missing field counts overlap because individual documents may contain multiple missing attributes.

#### 3.6.6 Consolidated Validation Summary

| Validation Metric | Result |
|---|---:|
| Total Documents | 32,951 |
| Validated Documents | 32,951 |
| Validation Coverage | 100% |
| Source Fields Assessed | 9 |
| Distinct BSON Type Combinations | 4 |
| Fully Populated Documents | 32,340 |
| Fully Populated Document Percentage | 98.15% |
| Documents with Missing Fields | 611 |
| Documents with Missing Fields Percentage | 1.85% |
| Documents with Unexpected BSON Types | 0 |
| Documents with Explicit Null Values | 0 |

#### 3.6.7 Data Quality Observations

- All populated source fields contain their expected BSON data types.
- All product identifiers are present and stored as strings.
- All seven numerical fields are confirmed as Int32 wherever populated.
- 610 products lack category, name length, description length and photo quantity information.
- Two products lack weight and dimensional information.
- One document contains only the product identifier among the nine original source fields.
- No unexpected BSON types or explicit null values were identified.

#### 3.6.8 Business Implications

Missing product categories may affect category-level sales and customer satisfaction analysis.

Products with missing category information should be retained and represented separately in category-based analysis to avoid silently excluding their associated merchandise sales.

Missing weight and dimensional information may limit product-level logistics analysis.

The findings are relevant to:

- BP01 — Sales and Product Performance
- BP02 — Delivery and Operational Efficiency
- BP03 — Customer Satisfaction and Reviews
- BP05 — Integrated Marketplace Performance and Strategic Recommendations

#### 3.6.9 Corrective Actions

No corrective BSON data type conversions are required.

No documents have been modified or deleted.

The formal data dictionary will be updated to reflect the confirmed Int32 numerical data types.

Missing product attributes will be investigated during subsequent validation milestones.

#### 3.6.10 Validation Limitations

Correct BSON data types do not establish product identifier uniqueness, numerical range validity or category translation coverage.

Missing product attributes must not be replaced with arbitrary values or zero without appropriate justification.

Business key uniqueness, numerical ranges and cross-collection relationships remain subject to further validation.

#### 3.6.11 Final Validation Status

**Status: Passed with missing values**

**Milestone 5B.4: Completed**

All 32,951 documents have been accounted for. No unexpected BSON data types were identified across the nine original source fields. All seven numerical fields are confirmed as Int32 wherever populated.

### 3.7 Sellers Collection

#### 3.7.1 Validation Details

- Collection: `sellers`
- Expected Document Count: 3,095
- Validated Document Count: 3,095
- Validation Coverage: 100%
- Source Fields Assessed: 4
- Distinct BSON Type Combinations: 1
- Validation Method: MongoDB Aggregation Pipeline
- Execution Tool: MongoDB Compass
- Pipeline Execution Status: Completed
- Validation Status: Passed

**Aggregation Pipeline:** [sellers.json](../validation/bson-types/sellers.json)

**Aggregation Results:** [sellers-results.json](../validation/bson-types/sellers-results.json)

#### 3.7.2 Validation Procedure

The aggregation pipeline used `$project` and `$type` to identify stored BSON data types across all four original source fields.

The `$group` stage used `$$ROOT` to group identical BSON type combinations, while `$sum` counted documents within each group. The results were sorted using `$sort` and exported in JSON format.

The MongoDB-generated `_id` field was excluded from the assessment.

#### 3.7.3 BSON Data Type Combination Results

| Group | seller_id | seller_zip_code_prefix | seller_city | seller_state | Document Count |
|---|---|---|---|---|---:|
| 1 | string | string | string | string | 3,095 |

Only one BSON data type combination was identified. The aggregation document count matches the imported collection document count.

#### 3.7.4 Field-wise Validation Results

| Field Name | Expected BSON Type | Expected Type Count | Missing Count | Unexpected Type Count |
|---|---|---:|---:|---:|
| seller_id | String | 3,095 | 0 | 0 |
| seller_zip_code_prefix | String | 3,095 | 0 | 0 |
| seller_city | String | 3,095 | 0 | 0 |
| seller_state | String | 3,095 | 0 | 0 |

#### 3.7.5 Consolidated Validation Summary

| Validation Metric | Result |
|---|---:|
| Total Documents | 3,095 |
| Validated Documents | 3,095 |
| Validation Coverage | 100% |
| Source Fields Assessed | 4 |
| Distinct BSON Type Combinations | 1 |
| Documents with All Expected BSON Types | 3,095 |
| Documents with Missing Fields | 0 |
| Documents with Unexpected BSON Types | 0 |
| Documents with Explicit Null Values | 0 |

#### 3.7.6 Data Quality Observations

- All four original source fields contain their expected BSON data types.
- No missing fields, explicit null values or unexpected BSON types were identified.
- Seller identifiers and geographical attributes are consistently stored as strings.
- String representation of ZIP code prefixes supports the preservation of leading zeros.

#### 3.7.7 Business Implications

Consistent seller identifier data types support logical joins between the sellers and order_items collections.

Seller city and state attributes support geographical sales analysis, seller performance assessment and delivery operations analysis.

The findings are relevant to:

- BP01 — Sales and Product Performance
- BP02 — Delivery and Operational Efficiency
- BP05 — Integrated Marketplace Performance and Strategic Recommendations

#### 3.7.8 Corrective Actions

No corrective BSON data type conversions are required.

No documents have been modified or deleted during this validation.

#### 3.7.9 Validation Limitations

Correct BSON data types do not establish seller identifier uniqueness, geographical accuracy or referential integrity.

Empty strings, duplicate records, ZIP code formats, state abbreviations and cross-collection relationships remain subject to further validation.

#### 3.7.10 Final Validation Status

**Status: Passed**

**Milestone 5B.5: Completed**

All 3,095 documents have been accounted for. All four original source fields contain their expected BSON data types, with no missing fields or unexpected BSON types identified.

### 3.8 Order Payments Collection

#### 3.8.1 Validation Details

- Collection: `order_payments`
- Expected Document Count: 103,886
- Validated Document Count: 103,886
- Validation Coverage: 100%
- Source Fields Assessed: 5
- Distinct BSON Type Combinations: 1
- Validation Method: MongoDB Aggregation Pipeline
- Execution Tool: MongoDB Compass
- Pipeline Execution Status: Completed
- Validation Status: Passed

**Aggregation Pipeline:** [order_payments.json](../validation/bson-types/order_payments.json)

**Aggregation Results:** [order_payments-results.json](../validation/bson-types/order_payments-results.json)

#### 3.8.2 Validation Procedure

The aggregation pipeline used `$project` and `$type` to identify stored BSON data types across all five original source fields.

The `$group` stage used `$$ROOT` to group identical BSON type combinations, while `$sum` counted documents within each group. The results were sorted using `$sort` and exported in JSON format.

The MongoDB-generated `_id` field was excluded from the assessment.

#### 3.8.3 BSON Data Type Combination Results

| Group | order_id | payment_sequential | payment_type | payment_installments | payment_value | Document Count |
|---|---|---|---|---|---|---:|
| 1 | string | int | string | int | decimal | 103,886 |

Only one BSON data type combination was identified. The aggregation document count matches the imported collection document count.

#### 3.8.4 Field-wise Validation Results

| Field Name | Expected BSON Type | Expected Type Count | Missing Count | Unexpected Type Count |
|---|---|---:|---:|---:|
| order_id | String | 103,886 | 0 | 0 |
| payment_sequential | Int32 | 103,886 | 0 | 0 |
| payment_type | String | 103,886 | 0 | 0 |
| payment_installments | Int32 | 103,886 | 0 | 0 |
| payment_value | Decimal128 | 103,886 | 0 | 0 |

#### 3.8.5 Consolidated Validation Summary

| Validation Metric | Result |
|---|---:|
| Total Documents | 103,886 |
| Validated Documents | 103,886 |
| Validation Coverage | 100% |
| Source Fields Assessed | 5 |
| Distinct BSON Type Combinations | 1 |
| Documents with All Expected BSON Types | 103,886 |
| Documents with Missing Fields | 0 |
| Documents with Unexpected BSON Types | 0 |
| Documents with Explicit Null Values | 0 |

#### 3.8.6 Data Quality Observations

- All five original source fields contain their expected BSON data types.
- No missing fields, explicit null values or unexpected BSON types were identified.
- Order identifiers and payment types are consistently stored as strings.
- Payment sequence and instalment counts are consistently stored as Int32.
- Payment values are consistently stored as Decimal128.

#### 3.8.7 Business Implications

The consistent Decimal128 representation supports precise payment aggregation and financial reconciliation.

Payment type and instalment information support the analysis of customer payment preferences and purchasing behaviour.

Payment records must be aggregated at the order level before reconciliation with merchandise values and freight charges to prevent double-counting.

The findings are relevant to:

- BP01 — Sales and Product Performance
- BP04 — Customer Purchasing and Retention Behaviour
- BP05 — Integrated Marketplace Performance and Strategic Recommendations

#### 3.8.8 Corrective Actions

No corrective BSON data type conversions are required.

No documents have been modified or deleted during this validation.

#### 3.8.9 Validation Limitations

Correct BSON data types do not establish the validity of payment amounts, payment categories or instalment counts.

The uniqueness of the composite business key consisting of `order_id` and `payment_sequential` remains to be validated.

Numerical ranges, categorical values, empty strings, duplicate records, cross-collection relationships and financial reconciliation remain subject to further validation.

#### 3.8.10 Final Validation Status

**Status: Passed**

**Milestone 5B.6: Completed**

All 103,886 documents have been accounted for. All five original source fields contain their expected BSON data types, with no missing fields or unexpected BSON types identified.

### 3.9 Order Reviews Collection

#### 3.9.1 Validation Details

- Collection: `order_reviews`
- Expected Document Count: 99,224
- Validated Document Count: 99,224
- Validation Coverage: 100%
- Source Fields Assessed: 7
- Distinct BSON Type Combinations: 4
- Validation Method: MongoDB Aggregation Pipeline
- Execution Tool: MongoDB Compass
- Pipeline Execution Status: Completed
- Validation Status: Passed with optional missing values

**Aggregation Pipeline:** [order_reviews.json](../validation/bson-types/order_reviews.json)

**Aggregation Results:** [order_reviews-results.json](../validation/bson-types/order_reviews-results.json)

#### 3.9.2 Validation Procedure

The aggregation pipeline used `$project` and `$type` to identify stored BSON data types across all seven original source fields.

The `$group` stage used `$$ROOT` to group identical BSON type combinations, while `$sum` counted documents within each group. The results were sorted using `$sort` and exported in JSON format.

The MongoDB-generated `_id` field was excluded from the assessment.

#### 3.9.3 BSON Data Type Combination Results

| Group | Review ID | Order ID | Score | Comment Title | Comment Message | Creation Date | Answer Timestamp | Document Count |
|---|---|---|---|---|---|---|---|---:|
| 1 | string | string | int | missing | missing | date | date | 56,518 |
| 2 | string | string | int | missing | string | date | date | 31,138 |
| 3 | string | string | int | string | string | date | date | 9,839 |
| 4 | string | string | int | string | missing | date | date | 1,729 |
| **Total** | | | | | | | | **99,224** |

The aggregation document count matches the imported collection document count.

#### 3.9.4 Field-wise Validation Results

| Field Name | Expected BSON Type | Expected Type Count | Missing Count | Unexpected Type Count |
|---|---|---:|---:|---:|
| review_id | String | 99,224 | 0 | 0 |
| order_id | String | 99,224 | 0 | 0 |
| review_score | Int32 | 99,224 | 0 | 0 |
| review_comment_title | String | 11,568 | 87,656 | 0 |
| review_comment_message | String | 40,977 | 58,247 | 0 |
| review_creation_date | Date | 99,224 | 0 | 0 |
| review_answer_timestamp | Date | 99,224 | 0 | 0 |

#### 3.9.5 Missing Value Summary

| Field Name | Missing Documents | Missing Percentage |
|---|---:|---:|
| review_comment_title | 87,656 | 88.34% |
| review_comment_message | 58,247 | 58.70% |

A total of 89,385 documents contain at least one missing optional source field.

Missing field counts overlap because individual review documents may lack both a title and a message.

No mandatory source fields are missing.

#### 3.9.6 Consolidated Validation Summary

| Validation Metric | Result |
|---|---:|
| Total Documents | 99,224 |
| Validated Documents | 99,224 |
| Validation Coverage | 100% |
| Source Fields Assessed | 7 |
| Distinct BSON Type Combinations | 4 |
| Fully Populated Documents | 9,839 |
| Fully Populated Document Percentage | 9.92% |
| Documents with Missing Optional Fields | 89,385 |
| Documents with Missing Optional Fields Percentage | 90.08% |
| Documents with Missing Mandatory Fields | 0 |
| Documents with Unexpected BSON Types | 0 |
| Documents with Explicit Null Values | 0 |

#### 3.9.7 Data Quality Observations

- All populated source fields contain their expected BSON data types.
- All review and order identifiers are present and stored as strings.
- All review scores are present and stored as Int32.
- Both review timestamp fields are consistently stored as BSON Date.
- Missing values are restricted to the two optional review comment fields.
- No unexpected BSON data types or explicit null values were identified.

#### 3.9.8 Business Implications

The availability of numerical review scores across all 99,224 review records provides a foundation for customer satisfaction analysis.

Missing written feedback does not indicate customer dissatisfaction and must not be treated as negative sentiment.

The consistent order identifier data type supports logical joins with the orders collection for analysing associations between delivery performance and customer satisfaction.

The findings are relevant to:

- BP02 — Delivery and Operational Efficiency
- BP03 — Customer Satisfaction and Reviews
- BP05 — Integrated Marketplace Performance and Strategic Recommendations

#### 3.9.9 Corrective Actions

No corrective BSON data type conversions are required.

Missing optional review comments will be preserved without arbitrary replacement.

No documents have been modified or deleted during this validation.

#### 3.9.10 Validation Limitations

Correct BSON data types do not establish review score validity, identifier uniqueness or timestamp consistency.

Review scores must be validated against the accepted range of 1 to 5.

Duplicate review records, multiple reviews associated with individual orders, empty strings and cross-collection relationships remain subject to further validation.

#### 3.9.11 Final Validation Status

**Status: Passed with optional missing values**

**Milestone 5B.7: Completed**

All 99,224 documents have been accounted for. All populated source fields contain their expected BSON data types. Missing values are restricted to optional review comment fields, and no unexpected BSON types were identified.

### 3.10 Product Category Translation Collection

#### 3.10.1 Validation Details

- Collection: `product_category_translation`
- Expected Document Count: 71
- Validated Document Count: 71
- Validation Coverage: 100%
- Source Fields Assessed: 2
- Distinct BSON Type Combinations: 1
- Validation Method: MongoDB Aggregation Pipeline
- Execution Tool: MongoDB Compass
- Pipeline Execution Status: Completed
- Validation Status: Passed

**Aggregation Pipeline:** [product_category_translation.json](../validation/bson-types/product_category_translation.json)

**Aggregation Results:** [product_category_translation-results.json](../validation/bson-types/product_category_translation-results.json)

#### 3.10.2 Validation Procedure

The aggregation pipeline used `$project` and `$type` to identify stored BSON data types across both original source fields.

The `$group` stage used `$$ROOT` to group identical BSON type combinations, while `$sum` counted documents within each group. The results were sorted using `$sort` and exported in JSON format.

The MongoDB-generated `_id` field was excluded from the assessment.

#### 3.10.3 BSON Data Type Combination Results

| Group | product_category_name | product_category_name_english | Document Count |
|---|---|---|---:|
| 1 | string | string | 71 |

Only one BSON data type combination was identified. The aggregation document count matches the imported collection document count.

#### 3.10.4 Field-wise Validation Results

| Field Name | Expected BSON Type | Expected Type Count | Missing Count | Unexpected Type Count |
|---|---|---:|---:|---:|
| product_category_name | String | 71 | 0 | 0 |
| product_category_name_english | String | 71 | 0 | 0 |

#### 3.10.5 Consolidated Validation Summary

| Validation Metric | Result |
|---|---:|
| Total Documents | 71 |
| Validated Documents | 71 |
| Validation Coverage | 100% |
| Source Fields Assessed | 2 |
| Distinct BSON Type Combinations | 1 |
| Documents with All Expected BSON Types | 71 |
| Documents with Missing Fields | 0 |
| Documents with Unexpected BSON Types | 0 |
| Documents with Explicit Null Values | 0 |

#### 3.10.6 Data Quality Observations

- Both original source fields contain their expected BSON data types.
- No missing fields, explicit null values or unexpected BSON types were identified.
- Portuguese and English product category names are consistently stored as strings.

#### 3.10.7 Business Implications

Consistent product category data types support logical joins between the products and product_category_translation collections.

English-language category labels will improve the interpretability of business analysis, dashboard visualizations and strategic recommendations.

The findings are relevant to:

- BP01 — Sales and Product Performance
- BP03 — Customer Satisfaction and Reviews
- BP05 — Integrated Marketplace Performance and Strategic Recommendations

#### 3.10.8 Corrective Actions

No corrective BSON data type conversions are required.

No documents have been modified or deleted during this validation.

#### 3.10.9 Validation Limitations

Correct BSON data types do not establish category name uniqueness, translation accuracy or translation coverage across the products collection.

Empty strings, duplicate category mappings and unmatched product categories remain subject to further validation.

#### 3.10.10 Final Validation Status

**Status: Passed**

**Milestone 5B.8: Completed**

All 71 documents have been accounted for. Both original source fields contain their expected BSON data types, with no missing fields or unexpected BSON types identified.

### 3.11 Consolidated BSON Data Type Validation

#### 3.11.1 Validation Overview

Comprehensive BSON data type validation has been completed across all eight collections of the `olist_ecommerce` database using MongoDB Compass aggregation pipelines.

All populated original source fields contain their expected BSON data types.

#### 3.11.2 Collection-wise Consolidated Results

| Collection | Source Fields | Documents Validated | Fully Populated Documents | Documents with Missing Fields | Unexpected BSON Types |
|---|---:|---:|---:|---:|---:|
| orders | 8 | 99,441 | 96,461 | 2,980 | 0 |
| customers | 5 | 99,441 | 99,441 | 0 | 0 |
| order_items | 7 | 112,650 | 112,650 | 0 | 0 |
| products | 9 | 32,951 | 32,340 | 611 | 0 |
| sellers | 4 | 3,095 | 3,095 | 0 | 0 |
| order_payments | 5 | 103,886 | 103,886 | 0 | 0 |
| order_reviews | 7 | 99,224 | 9,839 | 89,385 | 0 |
| product_category_translation | 2 | 71 | 71 | 0 | 0 |
| **Total** | **47** | **550,759** | **457,783** | **92,976** | **0** |

#### 3.11.3 Consolidated Validation Metrics

| Validation Metric | Result |
|---|---:|
| Total Collections | 8 |
| Collections Validated | 8 |
| Collection Validation Coverage | 100% |
| Total Documents | 550,759 |
| Documents Validated | 550,759 |
| Document Validation Coverage | 100% |
| Original Source Fields Assessed | 47 |
| Distinct Collection-specific BSON Type Combinations | 19 |
| Fully Populated Documents | 457,783 |
| Fully Populated Document Percentage | 83.12% |
| Documents with Missing Fields | 92,976 |
| Documents with Missing Fields Percentage | 16.88% |
| Documents with Unexpected BSON Types | 0 |
| Documents with Explicit Null Values | 0 |
| Collections Requiring BSON Type Conversions | 0 |

#### 3.11.4 Confirmed BSON Data Types

The following BSON data types were confirmed across populated original source fields:

| BSON Data Type | Number of Source Fields | Application |
|---|---:|---|
| String | 25 | Identifiers, categories, geographical attributes and comments |
| Int32 | 11 | Sequence identifiers, quantities, product attributes and review scores |
| Decimal128 | 3 | Merchandise prices, freight charges and payment values |
| Date | 8 | Order, shipping, delivery and review timestamps |

The MongoDB-generated `_id` fields were excluded from this validation.

#### 3.11.5 Consolidated Data Quality Observations

- All populated source fields contain their expected BSON data types.
- All monetary fields are consistently stored as Decimal128.
- All seven numerical product attributes are confirmed as Int32 wherever populated.
- Missing fields were identified in the orders, products and order_reviews collections.
- Missing review comments are optional and do not invalidate numerical review scores.
- No unexpected BSON types or explicit null values were identified.

#### 3.11.6 Corrective Actions and Decisions

- No BSON data type conversions are required.
- Missing values will be preserved pending further assessment.
- No documents have been modified or deleted during BSON validation.
- The formal data dictionary has been updated to reflect confirmed product numerical data types.
- All aggregation pipelines and their corresponding results have been documented in the GitHub repository.

#### 3.11.7 Reproducibility

All eight aggregation pipelines and their corresponding JSON results are available in the [BSON Validation Directory](../validation/bson-types/).

The pipelines can be reproduced using MongoDB Compass.

#### 3.11.8 Validation Limitations

Successful BSON data type validation does not establish overall dataset quality.

Missing values, empty strings, duplicate records, business key uniqueness, numerical ranges, categorical values, timestamp consistency, cross-collection relationships, category translation coverage and financial reconciliation remain subject to further validation.

#### 3.11.9 Final Validation Status

**Milestone 5B — Comprehensive BSON Data Type Validation**

**Status: Completed**

**Result: Passed with documented missing values**

All eight collections, 550,759 documents and 47 original source fields have been assessed.

The dataset is approved to proceed to the next data validation milestone, but is not yet approved for final business analysis.

## 4. Missing Value Assessment

### 4.1 Assessment Objectives

The missing value assessment aims to identify absent fields, explicit null values, empty strings and whitespace-only strings across all eight collections.

The assessment will evaluate their business implications and establish appropriate data treatment decisions.

### 4.2 Assessment Methodology

Existing BSON data type validation results will be reused to identify missing fields and explicit null values.

Additional MongoDB aggregation pipelines will be executed to identify empty and whitespace-only strings.

No source documents will be modified during the assessment.

### 4.3 Existing Missing Field Findings

#### 4.3.1 Collection-wise Summary

| Collection | Total Documents | Documents with Missing Fields | Missing Percentage |
|---|---:|---:|---:|
| orders | 99,441 | 2,980 | 3.00% |
| customers | 99,441 | 0 | 0.00% |
| order_items | 112,650 | 0 | 0.00% |
| products | 32,951 | 611 | 1.85% |
| sellers | 3,095 | 0 | 0.00% |
| order_payments | 103,886 | 0 | 0.00% |
| order_reviews | 99,224 | 89,385 | 90.08% |
| product_category_translation | 71 | 0 | 0.00% |
| **Total** | **550,759** | **92,976** | **16.88%** |

#### 4.3.2 Field-wise Missing Value Summary

| Collection | Field Name | Missing Count |
|---|---|---:|
| orders | order_approved_at | 160 |
| orders | order_delivered_carrier_date | 1,783 |
| orders | order_delivered_customer_date | 2,965 |
| products | product_category_name | 610 |
| products | product_name_lenght | 610 |
| products | product_description_lenght | 610 |
| products | product_photos_qty | 610 |
| products | product_weight_g | 2 |
| products | product_length_cm | 2 |
| products | product_height_cm | 2 |
| products | product_width_cm | 2 |
| order_reviews | review_comment_title | 87,656 |
| order_reviews | review_comment_message | 58,247 |
| **Total** | | **153,259** |

#### 4.3.3 Consolidated Findings

- Total collections assessed: 8
- Collections containing missing fields: 3
- Source fields affected: 13
- Documents containing missing fields: 92,976
- Total missing field occurrences: 153,259
- Documents containing explicit null values: 0

#### 4.3.4 Preliminary Observations

Missing order timestamps may be associated with incomplete order lifecycle stages.

Missing product attributes may affect category-level and product-level analysis.

Missing review comments are optional and do not invalidate numerical review scores.

Missing values will be preserved until business-specific treatment decisions are finalized.

#### 4.3.5 Assessment Status

**Milestone 5C.1: Completed**

Existing missing field and explicit null value findings have been consolidated from the BSON validation results.

Empty and whitespace-only string detection remains pending.

**Next Stage: Milestone 5C.2 — Empty and Whitespace-only String Detection**

### 4.4 Empty and Whitespace-only String Detection

Empty strings and whitespace-only strings are collectively classified as blank strings for this assessment.

The aggregation pipelines use `$trim`, `$eq`, `$cond`, `$group` and `$sum` to identify and count blank strings across the original String fields.

The pipelines are read-only and do not modify stored documents.

#### 4.4.1 Orders Collection

**Validation Details**

- Collection: `orders`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- String Fields Assessed: 3
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [orders.json](../validation/missing-values/orders.json)

**Aggregation Results:** [orders-blank-values-results.json](../validation/missing-values/orders-blank-values-results.json)

**Field-wise Validation Results**

| Field Name | Documents Assessed | Blank String Count | Blank Percentage | Status |
|---|---:|---:|---:|---|
| order_id | 99,441 | 0 | 0.00% | Passed |
| customer_id | 99,441 | 0 | 0.00% | Passed |
| order_status | 99,441 | 0 | 0.00% | Passed |

**Data Quality Observations**

- All three String fields have been assessed.
- No empty or whitespace-only strings were identified.
- Order identifiers, customer identifiers and order status values contain nonblank strings.

**Business Implications**

Nonblank order and customer identifiers support subsequent cross-collection relationship validation.

Nonblank order status values support order lifecycle classification and business performance analysis.

**Corrective Actions**

No corrective actions are required for blank strings. No source documents have been modified or deleted.

**Validation Limitations**

The absence of blank strings does not establish identifier uniqueness, referential integrity or order status validity.

Previously identified missing timestamp fields remain subject to missing value treatment decisions.

**Final Validation Status: Passed**

**Milestone 5C.2.1: Completed**

#### 4.4.2 Customers Collection

**Validation Details**

- Collection: `customers`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- String Fields Assessed: 5
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [customers.json](../validation/missing-values/customers.json)

**Aggregation Results:** [customers-blank-values-results.json](../validation/missing-values/customers-blank-values-results.json)

**Field-wise Validation Results**

| Field Name | Documents Assessed | Blank String Count | Blank Percentage | Status |
|---|---:|---:|---:|---|
| customer_id | 99,441 | 0 | 0.00% | Passed |
| customer_unique_id | 99,441 | 0 | 0.00% | Passed |
| customer_zip_code_prefix | 99,441 | 0 | 0.00% | Passed |
| customer_city | 99,441 | 0 | 0.00% | Passed |
| customer_state | 99,441 | 0 | 0.00% | Passed |

**Data Quality Observations**

- All five String fields have been assessed.
- No empty or whitespace-only strings were identified.
- All customer identifiers and geographical attributes contain nonblank strings.
- Previous BSON validation also confirmed the absence of missing fields and explicit null values.

**Business Implications**

Nonblank customer identifiers support cross-collection relationship validation and customer purchasing and retention analysis.

Nonblank geographical attributes support state-wise sales, delivery performance and customer satisfaction analysis.

The availability of customer_unique_id supports subsequent identification of repeat customers.

**Corrective Actions**

No corrective actions are required for blank strings. No source documents have been modified or deleted.

**Validation Limitations**

The absence of blank strings does not establish identifier uniqueness, geographical accuracy, postal code validity or referential integrity.

These conditions remain subject to further validation.

**Final Validation Status: Passed**

**Milestone 5C.2.2: Completed**

#### 4.4.3 Order Items Collection

**Validation Details**

- Collection: `order_items`
- Expected Document Count: 112,650
- Validated Document Count: 112,650
- Validation Coverage: 100%
- String Fields Assessed: 3
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [order_items.json](../validation/missing-values/order_items.json)

**Aggregation Results:** [order_items-blank-values-results.json](../validation/missing-values/order_items-blank-values-results.json)

**Field-wise Validation Results**

| Field Name | Documents Assessed | Blank String Count | Blank Percentage | Status |
|---|---:|---:|---:|---|
| order_id | 112,650 | 0 | 0.00% | Passed |
| product_id | 112,650 | 0 | 0.00% | Passed |
| seller_id | 112,650 | 0 | 0.00% | Passed |

**Data Quality Observations**

- All three String fields have been assessed.
- No empty or whitespace-only strings were identified.
- All order, product and seller identifiers contain nonblank strings.
- Previous BSON validation confirmed the absence of missing fields and explicit null values.

**Business Implications**

Nonblank identifiers support logical relationships between the order_items, orders, products and sellers collections.

These relationships are important for sales performance, product category analysis, seller performance and delivery efficiency assessment.

The findings are particularly relevant to BP01, BP02, BP03 and BP05.

**Corrective Actions**

No corrective actions are required for blank strings. No source documents have been modified or deleted.

**Validation Limitations**

The absence of blank strings does not establish referential integrity or composite business key uniqueness.

The uniqueness of the combination of order_id and order_item_id, along with cross-collection relationships, remains subject to further validation.

**Final Validation Status: Passed**

**Milestone 5C.2.3: Completed**

#### 4.4.4 Products Collection

**Validation Details**

- Collection: `products`
- Expected Document Count: 32,951
- Validated Document Count: 32,951
- Validation Coverage: 100%
- String Fields Assessed: 2
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [products.json](../validation/missing-values/products.json)

**Aggregation Results:** [products-blank-values-results.json](../validation/missing-values/products-blank-values-results.json)

**Field-wise Validation Results**

| Field Name | Documents Assessed | Nonblank Strings | Missing Count | Blank String Count | Status |
|---|---:|---:|---:|---:|---|
| product_id | 32,951 | 32,951 | 0 | 0 | Passed |
| product_category_name | 32,951 | 32,341 | 610 | 0 | Passed |

The missing field counts are carried forward from the previous BSON data type validation.

**Data Quality Observations**

- Both String fields have been assessed.
- No empty or whitespace-only strings were identified.
- All product identifiers contain nonblank strings.
- All populated product category names contain nonblank strings.
- The 610 previously identified missing product category fields are excluded from the blank string count.

**Business Implications**

Nonblank product identifiers support logical relationships between the products and order_items collections.

Populated product category names support category-level sales performance and customer satisfaction analysis.

Missing product categories require appropriate analytical treatment to prevent the exclusion of relevant sales records.

The findings are particularly relevant to BP01, BP03 and BP05.

**Corrective Actions**

No corrective actions are required for blank strings.

Previously identified missing product attributes will be preserved until missing value treatment decisions are finalized.

No source documents have been modified or deleted.

**Validation Limitations**

The absence of blank strings does not establish product identifier uniqueness, category validity or translation coverage.

Missing numerical product attributes remain subject to further assessment.

**Final Validation Status: Passed for blank string validation**

**Milestone 5C.2.4: Completed**

#### 4.4.5 Sellers Collection

**Validation Details**

- Collection: `sellers`
- Expected Document Count: 3,095
- Validated Document Count: 3,095
- Validation Coverage: 100%
- String Fields Assessed: 4
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [sellers.json](../validation/missing-values/sellers.json)

**Aggregation Results:** [sellers-blank-values-results.json](../validation/missing-values/sellers-blank-values-results.json)

**Field-wise Validation Results**

| Field Name | Documents Assessed | Blank String Count | Blank Percentage | Status |
|---|---:|---:|---:|---|
| seller_id | 3,095 | 0 | 0.00% | Passed |
| seller_zip_code_prefix | 3,095 | 0 | 0.00% | Passed |
| seller_city | 3,095 | 0 | 0.00% | Passed |
| seller_state | 3,095 | 0 | 0.00% | Passed |

**Data Quality Observations**

- All four String fields have been assessed.
- No empty or whitespace-only strings were identified.
- All seller identifiers and geographical attributes contain nonblank strings.
- Previous BSON validation confirmed the absence of missing fields and explicit null values.

**Business Implications**

Nonblank seller identifiers support logical relationships between the sellers and order_items collections.

Nonblank geographical attributes support seller-wise sales analysis, regional marketplace performance assessment and delivery efficiency analysis.

The findings are particularly relevant to BP01, BP02 and BP05.

**Corrective Actions**

No corrective actions are required for blank strings. No source documents have been modified or deleted.

**Validation Limitations**

The absence of blank strings does not establish seller identifier uniqueness, geographical accuracy, postal code validity or referential integrity.

These conditions remain subject to further validation.

**Final Validation Status: Passed**

**Milestone 5C.2.5: Completed**

#### 4.4.6 Order Payments Collection

**Validation Details**

- Collection: `order_payments`
- Expected Document Count: 103,886
- Validated Document Count: 103,886
- Validation Coverage: 100%
- String Fields Assessed: 2
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [order_payments.json](../validation/missing-values/order_payments.json)

**Aggregation Results:** [order_payments-blank-values-results.json](../validation/missing-values/order_payments-blank-values-results.json)

**Field-wise Validation Results**

| Field Name | Documents Assessed | Blank String Count | Blank Percentage | Status |
|---|---:|---:|---:|---|
| order_id | 103,886 | 0 | 0.00% | Passed |
| payment_type | 103,886 | 0 | 0.00% | Passed |

**Data Quality Observations**

- Both String fields have been assessed.
- No empty or whitespace-only strings were identified.
- All order identifiers and payment types contain nonblank strings.
- Previous BSON validation confirmed the absence of missing fields and explicit null values.

**Business Implications**

Nonblank order identifiers support logical relationships between the order_payments and orders collections.

Nonblank payment types support payment method analysis and customer purchasing behaviour assessment.

These findings also support subsequent order-level financial reconciliation.

The findings are particularly relevant to BP01, BP04 and BP05.

**Corrective Actions**

No corrective actions are required for blank strings. No source documents have been modified or deleted.

**Validation Limitations**

The absence of blank strings does not establish payment category validity, composite business key uniqueness, financial accuracy or referential integrity.

Payment categories such as not_defined are not classified as blank strings and will be assessed separately during categorical value validation.

**Final Validation Status: Passed**

**Milestone 5C.2.6: Completed**

#### 4.4.7 Order Reviews Collection

**Validation Details**

- Collection: `order_reviews`
- Expected Document Count: 99,224
- Validated Document Count: 99,224
- Validation Coverage: 100%
- String Fields Assessed: 4
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [order_reviews.json](../validation/missing-values/order_reviews.json)

**Aggregation Results:** [order_reviews-blank-values-results.json](../validation/missing-values/order_reviews-blank-values-results.json)

**Field-wise Validation Results**

| Field Name | Documents Assessed | Missing Count | Blank String Count | Blank Percentage | Status |
|---|---:|---:|---:|---:|---|
| review_id | 99,224 | 0 | 0 | 0.000% | Passed |
| order_id | 99,224 | 0 | 0 | 0.000% | Passed |
| review_comment_title | 99,224 | 87,656 | 2 | 0.002% | Optional blanks |
| review_comment_message | 99,224 | 58,247 | 27 | 0.027% | Optional blanks |

Missing field counts are carried forward from the previous BSON data type validation. Blank percentages are calculated using the total collection document count.

**Data Quality Observations**

- All four String fields have been assessed.
- All review and order identifiers contain nonblank strings.
- Two blank review comment titles were identified.
- Twenty-seven blank review comment messages were identified.
- A total of 29 blank string occurrences were detected.
- All identified blank strings belong to optional review comment fields.
- Previously identified missing fields are excluded from the blank string counts.

**Business Implications**

Nonblank review and order identifiers support subsequent cross-collection relationship validation.

Missing or blank written feedback does not necessarily indicate customer dissatisfaction.

Review records containing valid numerical ratings remain useful for customer satisfaction analysis.

The findings are particularly relevant to BP03 and BP05.

**Corrective Actions**

- Preserve all original review records.
- Do not replace blank comments with fabricated feedback.
- Exclude blank and missing comments from any written feedback analysis.
- Retain eligible numerical review scores for customer satisfaction analysis.
- Finalize missing value treatment decisions during Milestone 5C.3.

No source documents have been modified or deleted.

**Validation Limitations**

The 29 blank string occurrences do not necessarily represent 29 distinct documents.

The absence of blank identifiers does not establish identifier uniqueness or referential integrity.

Numerical review score validity remains subject to further validation.

**Final Validation Status: Passed with optional blank values**

**Milestone 5C.2.7: Completed**

#### 4.4.8 Product Category Translation Collection

**Validation Details**

- Collection: `product_category_translation`
- Expected Document Count: 71
- Validated Document Count: 71
- Validation Coverage: 100%
- String Fields Assessed: 2
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [product_category_translation.json](../validation/missing-values/product_category_translation.json)

**Aggregation Results:** [product_category_translation-blank-values-results.json](../validation/missing-values/product_category_translation-blank-values-results.json)

**Field-wise Validation Results**

| Field Name | Documents Assessed | Blank String Count | Blank Percentage | Status |
|---|---:|---:|---:|---|
| product_category_name | 71 | 0 | 0.00% | Passed |
| product_category_name_english | 71 | 0 | 0.00% | Passed |

**Data Quality Observations**

- Both String fields have been assessed.
- No empty or whitespace-only strings were identified.
- All Portuguese and English product category names contain nonblank strings.
- Previous BSON validation confirmed the absence of missing fields and explicit null values.

**Business Implications**

Nonblank category names support Portuguese-to-English product category mapping.

The translation collection supports category-wise sales performance analysis, customer satisfaction analysis and understandable dashboard labels.

The findings are particularly relevant to BP01, BP03 and BP05.

**Corrective Actions**

No corrective actions are required for blank strings. No source documents have been modified or deleted.

**Validation Limitations**

The absence of blank strings does not establish category key uniqueness, translation accuracy or translation coverage.

These conditions remain subject to further validation.

**Final Validation Status: Passed**

**Milestone 5C.2.8: Completed**

### 4.6 Consolidated Missing Value Assessment

#### 4.6.1 Collection-wise Assessment Results

| Collection | Documents Assessed | Missing Field Occurrences | Explicit Null Values | Blank String Occurrences |
|---|---:|---:|---:|---:|
| orders | 99,441 | 4,908 | 0 | 0 |
| customers | 99,441 | 0 | 0 | 0 |
| order_items | 112,650 | 0 | 0 | 0 |
| products | 32,951 | 2,448 | 0 | 0 |
| sellers | 3,095 | 0 | 0 | 0 |
| order_payments | 103,886 | 0 | 0 | 0 |
| order_reviews | 99,224 | 145,903 | 0 | 29 |
| product_category_translation | 71 | 0 | 0 | 0 |
| **Total** | **550,759** | **153,259** | **0** | **29** |

#### 4.6.2 Consolidated Assessment Metrics

| Metric | Result |
|---|---:|
| Collections assessed | 8 |
| Documents assessed | 550,759 |
| Original source fields assessed for missing values | 47 |
| String fields assessed for blank values | 25 |
| Collections containing missing fields | 3 |
| Fields affected by missing values | 13 |
| Documents containing at least one missing field | 92,976 |
| Missing field occurrences | 153,259 |
| Explicit null values | 0 |
| Collections containing blank strings | 1 |
| Fields containing blank strings | 2 |
| Blank string occurrences | 29 |
| Combined missing and blank field occurrences | 153,288 |
| Source documents modified | 0 |
| Source documents deleted | 0 |

#### 4.6.3 Key Data Quality Findings

- Missing fields were identified in the orders, products and order_reviews collections.
- Approximately 95.20% of missing field occurrences belong to optional review comment fields.
- All 29 blank string occurrences belong to optional review comment fields.
- No missing or blank business identifiers were identified.
- No explicit null values were detected.
- Five collections contain neither missing fields nor blank strings.

#### 4.6.4 Approved Treatment Strategy

The project adopts retention with analytical filtering as its missing value treatment strategy.

- Missing timestamps will be excluded from calculations requiring those timestamps.
- Missing product categories will receive a derived Unknown Category label during analysis.
- Missing numerical product attributes will be excluded from relevant calculations.
- Missing and blank review comments will be excluded from written feedback analysis.
- Eligible numerical review scores will be retained.
- Original source documents will remain unchanged.

Detailed treatment decisions are documented in Section 4.5.

#### 4.6.5 Reproducibility

All collection-wise aggregation pipelines and actual blank string validation results are maintained in the [Missing Value Validation Directory](../validation/missing-values/).

Previously identified missing field and null value results are maintained in the [BSON Validation Directory](../validation/bson-types/).

All validation pipelines were executed using MongoDB Compass.

#### 4.6.6 Assessment Limitations

Missing and blank field occurrences must not be interpreted as distinct document counts.

The overlap between documents containing missing fields and documents containing blank strings has not been separately quantified.

The absence of missing or blank identifiers does not establish business key uniqueness or referential integrity.

Numerical validity, timestamp consistency, categorical validity and cross-collection relationships remain subject to further validation.

#### 4.6.7 Final Assessment Status

- [x] Existing missing field findings consolidated
- [x] Empty and whitespace-only string detection completed
- [x] Missing value treatment decisions approved
- [x] Consolidated assessment documented
- [x] Original source documents preserved

**Final Assessment Status: Passed with documented missing and optional blank values**

**Milestone 5C — Missing Value Assessment: Completed**

**Next Milestone: 5D — Duplicate Detection and Business Key Validation**

## 5. Duplicate Detection and Business Key Validation

### 5.1 Validation Objectives

- Identify repeated business identifiers.
- Validate single-field and composite business keys.
- Quantify excess documents associated with repeated keys.
- Distinguish legitimate repeated identifiers from erroneous duplicate records.
- Prevent double counting during subsequent business analysis.
- Determine appropriate duplicate treatment decisions.

### 5.2 Validation Methodology

MongoDB aggregation pipelines are used to group documents by their expected business keys and calculate occurrence counts.

The validation methodology uses the following aggregation operators:

| Operator | Purpose |
|---|---|
| `$group` | Group documents by business identifiers |
| `$sum` | Calculate document and identifier counts |
| `$cond` | Apply conditional counting |
| `$gt` | Identify identifiers occurring more than once |
| `$subtract` | Calculate excess documents associated with repeated keys |

Distinct business keys represent the total number of different key values.

Repeated business keys represent key values occurring more than once.

Excess duplicate documents represent the number of documents exceeding one document per business key. These are not necessarily identical duplicate records.

MongoDB-generated `_id` fields are excluded from business key grouping.

All validation pipelines are read-only and executed using MongoDB Compass.

### 5.3 Collection-wise Duplicate Validation

#### 5.3.1 Orders Collection

**Validation Details**

- Collection: `orders`
- Business Key: `order_id`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [orders.json](../validation/duplicates/orders.json)

**Aggregation Results:** [orders-duplicate-validation-results.json](../validation/duplicates/orders-duplicate-validation-results.json)

**Validation Results**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,441 |
| Distinct order IDs | 99,441 |
| Repeated order IDs | 0 |
| Excess duplicate documents | 0 |
| Business key uniqueness | 100% |

**Data Quality Observations**

- All order IDs are unique.
- No repeated business keys were identified.
- No excess duplicate documents were detected.
- Previous validation confirmed that no order IDs are missing, null or blank.
- The order_id field satisfies the expected logical primary key requirements.

**Business Implications**

Unique order identifiers support accurate order counting, order-level analysis and cross-collection joins.

The findings support all five approved business problem statements.

**Corrective Actions**

No duplicate treatment is required. All original documents have been preserved.

**Validation Limitations**

Business key uniqueness does not establish cross-collection referential integrity or verify that different order IDs represent different real-world transactions.

Cross-collection relationships will be validated during Milestone 5G.

**Final Validation Status: Passed**

**Milestone 5D.1: Completed**

#### 5.3.2 Customers Collection

**Validation Details**

- Collection: `customers`
- Business Key: `customer_id`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [customers.json](../validation/duplicates/customers.json)

**Aggregation Results:** [customers-duplicate-validation-results.json](../validation/duplicates/customers-duplicate-validation-results.json)

**Validation Results**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,441 |
| Distinct customer IDs | 99,441 |
| Repeated customer IDs | 0 |
| Excess duplicate documents | 0 |
| Business key uniqueness | 100% |

**Data Quality Observations**

- All customer_id values are unique.
- No repeated business keys were identified.
- No excess duplicate documents were detected.
- Previous validation confirmed that no customer IDs are missing, null or blank.
- The customer_id field satisfies the expected logical primary key requirements.
- The customer_unique_id field is intentionally excluded from uniqueness validation because repeated values can represent repeat customers.

**Business Implications**

Unique customer IDs support accurate joins between the orders and customers collections.

The customer_unique_id field will be used to identify distinct customers and assess repeat purchasing behaviour during BP04.

The findings support all five approved business problem statements.

**Corrective Actions**

No duplicate treatment is required. All original documents have been preserved.

**Validation Limitations**

Customer ID uniqueness does not establish referential integrity between the orders and customers collections.

#### 5.3.3 Order Items Collection

**Validation Details**

- Collection: `order_items`
- Composite Business Key: `order_id` + `order_item_id`
- Expected Document Count: 112,650
- Validated Document Count: 112,650
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [order_items.json](../validation/duplicates/order_items.json)

**Aggregation Results:** [order_items-duplicate-validation-results.json](../validation/duplicates/order_items-duplicate-validation-results.json)

**Validation Results**

| Metric | Result |
|---|---:|
| Total documents assessed | 112,650 |
| Distinct composite keys | 112,650 |
| Repeated composite keys | 0 |
| Excess duplicate documents | 0 |
| Composite business key uniqueness | 100% |

**Data Quality Observations**

- All composite business keys are unique.
- No repeated combinations of order_id and order_item_id were identified.
- No excess duplicate documents were detected.
- Previous validation confirmed that neither component of the composite key contains missing or null values.
- The combination of order_id and order_item_id satisfies the expected composite business key requirements.

**Business Implications**

Composite business key uniqueness supports accurate order item counting, merchandise sales calculations and freight charge aggregation.

The findings are particularly relevant to BP01, BP02, BP03 and BP05.

**Corrective Actions**

No duplicate treatment is required. All original documents have been preserved.

**Validation Limitations**

Composite business key uniqueness does not establish referential integrity with the orders, products or sellers collections.

Individual order_id and order_item_id values may legitimately repeat.

Numerical validity and cross-collection relationships remain subject to further validation.

**Final Validation Status: Passed**

**Milestone 5D.3: Completed**
The number of distinct real-world customers and repeat customers has not been assessed during this milestone.

**Final Validation Status: Passed**

**Milestone 5D.2: Completed**

#### 5.3.4 Products Collection

**Validation Details**

- Collection: `products`
- Business Key: `product_id`
- Expected Document Count: 32,951
- Validated Document Count: 32,951
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [products.json](../validation/duplicates/products.json)

**Aggregation Results:** [products-duplicate-validation-results.json](../validation/duplicates/products-duplicate-validation-results.json)

**Validation Results**

| Metric | Result |
|---|---:|
| Total documents assessed | 32,951 |
| Distinct product IDs | 32,951 |
| Repeated product IDs | 0 |
| Excess duplicate documents | 0 |
| Business key uniqueness | 100% |

**Data Quality Observations**

- All product IDs are unique.
- No repeated business keys were identified.
- No excess duplicate documents were detected.
- Previous validation confirmed that no product IDs are missing, null or blank.
- Products containing missing attributes were included in the assessment.
- The product_id field satisfies the expected logical primary key requirements.

**Business Implications**

Unique product identifiers support accurate joins between the products and order_items collections.

Product key uniqueness reduces the risk of unintended record multiplication during category-wise sales and customer satisfaction analysis.

The findings are particularly relevant to BP01, BP03 and BP05.

**Corrective Actions**

No duplicate treatment is required. All original documents have been preserved.

Previously approved missing value treatment decisions remain applicable.

**Validation Limitations**

Product ID uniqueness does not establish referential integrity with the order_items collection.

Product category translation coverage and numerical attribute validity remain subject to further validation.

**Final Validation Status: Passed**

**Milestone 5D.4: Completed**

#### 5.3.5 Sellers Collection

**Validation Details**

- Collection: `sellers`
- Business Key: `seller_id`
- Expected Document Count: 3,095
- Validated Document Count: 3,095
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [sellers.json](../validation/duplicates/sellers.json)

**Aggregation Results:** [sellers-duplicate-validation-results.json](../validation/duplicates/sellers-duplicate-validation-results.json)

**Validation Results**

| Metric | Result |
|---|---:|
| Total documents assessed | 3,095 |
| Distinct seller IDs | 3,095 |
| Repeated seller IDs | 0 |
| Excess duplicate documents | 0 |
| Business key uniqueness | 100% |

**Data Quality Observations**

- All seller IDs are unique.
- No repeated business keys were identified.
- No excess duplicate documents were detected.
- Previous validation confirmed that no seller IDs are missing, null or blank.
- The seller_id field satisfies the expected logical primary key requirements.

**Business Implications**

Unique seller identifiers support accurate joins between the sellers and order_items collections.

Seller key uniqueness reduces the risk of unintended record multiplication during seller-level sales and delivery performance analysis.

The findings are particularly relevant to BP01, BP02 and BP05.

**Corrective Actions**

No duplicate treatment is required. All original documents have been preserved.

**Validation Limitations**

Seller ID uniqueness does not establish referential integrity with the order_items collection.

Seller-associated delivery delays cannot automatically be attributed to individual sellers.

Cross-collection relationships remain subject to further validation.

**Final Validation Status: Passed**

**Milestone 5D.5: Completed**

#### 5.3.6 Order Payments Collection

**Validation Details**

- Collection: `order_payments`
- Composite Business Key: `order_id` + `payment_sequential`
- Expected Document Count: 103,886
- Validated Document Count: 103,886
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [order_payments.json](../validation/duplicates/order_payments.json)

**Aggregation Results:** [order_payments-duplicate-validation-results.json](../validation/duplicates/order_payments-duplicate-validation-results.json)

**Validation Results**

| Metric | Result |
|---|---:|
| Total documents assessed | 103,886 |
| Distinct composite keys | 103,886 |
| Repeated composite keys | 0 |
| Excess duplicate documents | 0 |
| Composite business key uniqueness | 100% |

**Data Quality Observations**

- All composite business keys are unique.
- No repeated combinations of order_id and payment_sequential were identified.
- No excess duplicate documents were detected.
- Previous validation confirmed that neither component of the composite key contains missing or null values.
- The combination of order_id and payment_sequential satisfies the expected composite business key requirements.

**Business Implications**

Composite business key uniqueness supports accurate payment aggregation and reduces the risk of duplicate counting of payment values.

The findings support BP01, BP04 and BP05, as well as the upcoming financial reconciliation milestone.

**Corrective Actions**

No duplicate treatment is required. All original documents have been preserved.

**Validation Limitations**

Composite business key uniqueness does not establish referential integrity with the orders collection.

Individual order_id and payment_sequential values may legitimately repeat.

Payment amount accuracy, numerical validity and financial reconciliation remain subject to further validation.

**Final Validation Status: Passed**

**Milestone 5D.6: Completed**

#### 5.3.7 Order Reviews Collection

**Validation Details**

- Collection: `order_reviews`
- Identifiers Assessed: `review_id` and `order_id`
- Validated Composite Business Key: `review_id` + `order_id`
- Expected Document Count: 99,224
- Validated Document Count: 99,224
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [order_reviews.json](../validation/duplicates/order_reviews.json)

**Aggregation Results:** [order_reviews-duplicate-validation-results.json](../validation/duplicates/order_reviews-duplicate-validation-results.json)

**Validation Methodology**

The `$facet` aggregation stage was used to perform four independent assessments within a single pipeline execution:

- Review ID uniqueness
- Order ID uniqueness
- Composite business key uniqueness
- Exact source record duplication

The automatically generated MongoDB `_id` field was excluded from the exact duplicate assessment.

**Validation Results**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,224 |
| Distinct review IDs | 98,410 |
| Repeated review IDs | 789 |
| Excess records by review ID | 814 |
| Distinct order IDs | 98,673 |
| Orders with multiple reviews | 547 |
| Excess records by order ID | 551 |
| Distinct composite keys | 99,224 |
| Repeated composite keys | 0 |
| Excess records by composite key | 0 |
| Distinct source records | 99,224 |
| Exact duplicate record groups | 0 |
| Excess exact duplicate documents | 0 |
| Composite business key uniqueness | 100% |

**Data Quality Observations**

- Neither review_id nor order_id is individually unique.
- A total of 789 review IDs occur more than once.
- A total of 547 orders are associated with multiple review records.
- All combinations of review_id and order_id are unique.
- No exact duplicate source records were detected.
- The combination of review_id and order_id satisfies the logical composite business key requirements in the current dataset.
- Previous validation confirmed that neither identifier contains missing, null or blank values.

**Business Implications**

The presence of multiple review records associated with individual orders requires careful consideration during customer satisfaction analysis.

Review-level and order-level metrics must be distinguished to prevent unintended weighting or double counting.

For order-level satisfaction analysis, review records should be aggregated at the order_id level before joining with other collections.

The findings are particularly relevant to BP02, BP03 and BP05.

**Corrective Actions**

- Retain all 99,224 original review documents.
- Adopt review_id and order_id as the logical composite business key.
- Do not delete records solely because an individual identifier is repeated.
- Establish an appropriate order-level review aggregation strategy before business analysis.
- Preserve previously approved missing and blank value treatment decisions.

**Validation Limitations**

The assessment establishes composite key uniqueness but does not establish the business reason for repeated individual identifiers.

Referential integrity, review score validity and timestamp consistency remain subject to further validation.

**Final Validation Status: Passed with documented identifier repetitions**

**Milestone 5D.7: Completed**

#### 5.3.8 Product Category Translation Collection

**Validation Details**

- Collection: `product_category_translation`
- Business Key: `product_category_name`
- Expected Document Count: 71
- Validated Document Count: 71
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [product_category_translation.json](../validation/duplicates/product_category_translation.json)

**Aggregation Results:** [product_category_translation-duplicate-validation-results.json](../validation/duplicates/product_category_translation-duplicate-validation-results.json)

**Validation Results**

| Metric | Result |
|---|---:|
| Total documents assessed | 71 |
| Distinct Portuguese category names | 71 |
| Repeated Portuguese category names | 0 |
| Excess duplicate documents | 0 |
| Business key uniqueness | 100% |

**Data Quality Observations**

- All Portuguese product category names are unique.
- No repeated business keys were identified.
- No excess duplicate documents were detected.
- Previous validation confirmed that neither Portuguese nor English category names contain missing, null or blank values.
- The product_category_name field satisfies the expected logical primary key requirements.

**Business Implications**

Unique Portuguese category names support accurate joins between the products and product_category_translation collections.

Business key uniqueness prevents unintended record multiplication during category-wise sales and customer satisfaction analysis.

The findings are particularly relevant to BP01, BP03 and BP05.

**Corrective Actions**

No duplicate treatment is required. All 71 original translation documents have been preserved.

**Validation Limitations**

Portuguese category name uniqueness does not establish English category name uniqueness, translation accuracy or complete translation coverage across the products collection.

Product category translation coverage will be assessed separately during Milestone 5H.

**Final Validation Status: Passed**

**Milestone 5D.8: Completed**

### 5.4 Duplicate Treatment Decisions

#### 5.4.1 Treatment Strategy

A non-destructive data retention strategy has been adopted following comprehensive duplicate detection and business key validation across all eight collections.

All 550,759 original documents will be retained.

No records will be deleted or modified solely on the basis of repeated individual identifiers.

#### 5.4.2 Collection-wise Treatment Decisions

| Collection | Validated Business Key | Treatment Decision |
|---|---|---|
| orders | order_id | Retain all documents |
| customers | customer_id | Retain all documents |
| order_items | order_id + order_item_id | Retain all documents |
| products | product_id | Retain all documents |
| sellers | seller_id | Retain all documents |
| order_payments | order_id + payment_sequential | Retain all documents |
| order_reviews | review_id + order_id | Retain all documents and adopt composite business key |
| product_category_translation | product_category_name | Retain all documents |

#### 5.4.3 Order Reviews Treatment

The order reviews collection contains:

- 99,224 review documents
- 98,410 distinct review IDs
- 789 repeated review IDs
- 98,673 distinct order IDs
- 547 orders associated with multiple reviews
- 99,224 distinct composite business keys
- Zero exact duplicate source records

The following treatment decisions have been adopted:

- Preserve all original review documents.
- Adopt review_id and order_id as the logical composite business key.
- Do not classify repeated individual identifiers as erroneous duplicates without supporting evidence.
- Distinguish review-level metrics from order-level metrics.
- Aggregate eligible reviews at the order level before performing order-level satisfaction analysis.
- Finalize the order-level review aggregation methodology before BP03 analysis.

#### 5.4.4 General Analytical Guidelines

- Use validated business keys when joining collections.
- Preserve legitimate one-to-many relationships.
- Avoid unintended record multiplication during aggregation.
- Use customer_unique_id for customer retention analysis without treating repeated customer_unique_id values as duplicate records.
- Aggregate order items, payments and reviews at the appropriate analytical level before combining them.
- Maintain previously approved missing and blank value treatment decisions.

#### 5.4.5 Final Treatment Status

| Metric | Result |
|---|---:|
| Collections assessed | 8 |
| Original documents assessed | 550,759 |
| Documents retained | 550,759 |
| Documents deleted | 0 |
| Documents modified | 0 |
| Document retention rate | 100% |
| Collections requiring duplicate removal | 0 |

All original source documents have been preserved.

The business reasons for repeated individual review identifiers remain unverified. Cross-collection referential integrity remains subject to further validation.

**Final Treatment Status: Non-destructive retention adopted**

**Milestone 5D.9: Completed**

### 5.5 Consolidated Duplicate Detection and Business Key Validation Assessment

#### 5.5.1 Collection-wise Validation Summary

| Collection | Validated Business Key | Documents Assessed | Distinct Keys | Repeated Keys | Status |
|---|---|---:|---:|---:|---|
| orders | order_id | 99,441 | 99,441 | 0 | Passed |
| customers | customer_id | 99,441 | 99,441 | 0 | Passed |
| order_items | order_id + order_item_id | 112,650 | 112,650 | 0 | Passed |
| products | product_id | 32,951 | 32,951 | 0 | Passed |
| sellers | seller_id | 3,095 | 3,095 | 0 | Passed |
| order_payments | order_id + payment_sequential | 103,886 | 103,886 | 0 | Passed |
| order_reviews | review_id + order_id | 99,224 | 99,224 | 0 | Passed with documented identifier repetitions |
| product_category_translation | product_category_name | 71 | 71 | 0 | Passed |
| **Total** | | **550,759** | **550,759** | **0** | **Passed** |

#### 5.5.2 Consolidated Validation Metrics

| Metric | Result |
|---|---:|
| Collections assessed | 8 |
| Total documents assessed | 550,759 |
| Validation coverage | 100% |
| Single-field business keys validated | 5 |
| Composite business keys validated | 3 |
| Distinct validated business keys across collections | 550,759 |
| Repeated validated business keys | 0 |
| Excess documents by validated business keys | 0 |
| Exact duplicate source records detected | 0 |
| Collections requiring duplicate removal | 0 |
| Documents deleted | 0 |
| Documents modified | 0 |
| Document retention rate | 100% |

#### 5.5.3 Key Findings

- All eight collections satisfy their validated logical business key uniqueness requirements.
- Five collections use single-field business keys.
- Three collections use composite business keys.
- The order reviews collection contains 789 repeated review IDs and 547 orders associated with multiple reviews.
- All review_id and order_id combinations are unique.
- No exact duplicate source records were detected in the order reviews collection.
- Business key uniqueness in the remaining seven collections rules out identical source records sharing the same validated keys.

#### 5.5.4 Approved Treatment Strategy

A non-destructive data retention strategy has been adopted.

All 550,759 original documents have been retained without modification or deletion.

Repeated individual review identifiers will be handled through appropriate analytical aggregation rather than arbitrary record removal.

#### 5.5.5 Business Implications

Validated business keys support:

- Accurate merchandise sales and payment aggregation.
- Reliable customer and seller identification.
- Prevention of unintended record multiplication during collection joins.
- Appropriate review-level and order-level customer satisfaction analysis.
- Reproducible analysis across all five business problem statements.

#### 5.5.6 Reproducibility

All eight aggregation pipelines and their corresponding actual validation results are maintained in the [Duplicate Validation Directory](../validation/duplicates/).

All assessments were performed using MongoDB Compass without modifying the original source documents.

#### 5.5.7 Validation Limitations

- Business key uniqueness does not establish cross-collection referential integrity.
- The business reasons for repeated individual review identifiers remain unverified.
- Logical business keys have been validated against the current dataset but are not necessarily enforced through unique indexes.
- Numerical validity, timestamp consistency, translation coverage and financial reconciliation remain subject to further validation.

#### 5.5.8 Final Validation Status

All eight collections have successfully completed duplicate detection and logical business key validation.

**Final Validation Status: Passed**

**Milestone 5D.10: Completed**

**Milestone 5D — Duplicate Detection and Business Key Validation: Completed**

**Next Milestone: 5E — Numerical Range and Categorical Value Validation**

## 6. Numerical Range and Categorical Value Validation

### 6.1 Validation Objectives

- Validate numerical values against expected business ranges.
- Identify unexpected categorical values.
- Distinguish invalid values from unusual but potentially legitimate values.
- Assess the business implications of identified anomalies.
- Document appropriate non-destructive treatment decisions.

### 6.2 Validation Methodology

Numerical range and categorical value validation is performed using read-only MongoDB aggregation pipelines in MongoDB Compass.

Previously documented missing values are distinguished from invalid values.

Unexpected or unusual values are investigated before corrective actions are recommended.

Aggregation pipelines and actual results are maintained in the `project/validation/value-ranges/` directory.

### 6.3 Collection-wise Value Validation

#### 6.3.1 Orders Collection

**Validation Details**

- Collection: `orders`
- Field Validated: `order_status`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [orders.json](../validation/value-ranges/orders.json)

**Aggregation Results:** [orders-range-results.json](../validation/value-ranges/orders-range-results.json)

**Validation Results**

| Order Status | Total Orders | Percentage | Validation Status |
|---|---:|---:|---|
| delivered | 96,478 | 97.020% | Valid |
| shipped | 1,107 | 1.113% | Valid |
| canceled | 625 | 0.629% | Valid |
| unavailable | 609 | 0.612% | Valid |
| invoiced | 314 | 0.316% | Valid |
| processing | 301 | 0.303% | Valid |
| created | 5 | 0.005% | Valid |
| approved | 2 | 0.002% | Valid |
| **Total** | **99,441** | **100%** | **Valid** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,441 |
| Expected categories | 8 |
| Observed categories | 8 |
| Valid categories | 8 |
| Invalid categories | 0 |
| Documents containing valid statuses | 99,441 |
| Documents containing invalid statuses | 0 |
| Categorical validity | 100% |

**Data Quality Observations**

- All eight expected order status categories are present.
- No unexpected order status categories were identified.
- Delivered orders account for approximately 97.02% of all recorded orders.
- The combined category counts match the original collection document count.

**Business Implications**

Validated order statuses support reliable order filtering, sales analysis, delivery performance assessment and customer purchasing analysis.

The observed delivered-order proportion provides a preliminary operational insight for BP02 and BP05.

**Corrective Actions**

No categorical value treatment is required. All original documents have been preserved.

**Validation Limitations**

Categorical validity does not establish consistency between order statuses and delivery timestamps.

The delivered-order proportion does not represent the on-time delivery rate.

Timestamp consistency will be assessed separately during Milestone 5F.

**Final Validation Status: Passed**

**Milestone 5E.1: Completed**

#### 6.3.2 Customers Collection

**Validation Details**

- Collection: `customers`
- Fields Validated: `customer_state`, `customer_zip_code_prefix`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [customers.json](../validation/value-ranges/customers.json)

**Aggregation Results:** [customers-range-results.json](../validation/value-ranges/customers-range-results.json)

**State-wise Distribution**

| State | Customer Records | Validation Status |
|---|---:|---|
| SP | 41,746 | Valid |
| RJ | 12,852 | Valid |
| MG | 11,635 | Valid |
| RS | 5,466 | Valid |
| PR | 5,045 | Valid |
| SC | 3,637 | Valid |
| BA | 3,380 | Valid |
| DF | 2,140 | Valid |
| ES | 2,033 | Valid |
| GO | 2,020 | Valid |
| PE | 1,652 | Valid |
| CE | 1,336 | Valid |
| PA | 975 | Valid |
| MT | 907 | Valid |
| MA | 747 | Valid |
| MS | 715 | Valid |
| PB | 536 | Valid |
| PI | 495 | Valid |
| RN | 485 | Valid |
| AL | 413 | Valid |
| SE | 350 | Valid |
| TO | 280 | Valid |
| RO | 253 | Valid |
| AM | 148 | Valid |
| AC | 81 | Valid |
| AP | 68 | Valid |
| RR | 46 | Valid |
| **Total** | **99,441** | **Valid** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,441 |
| Fields validated | 2 |
| Expected state categories | 27 |
| Observed state categories | 27 |
| Valid state abbreviations | 99,441 |
| Invalid state abbreviations | 0 |
| Valid ZIP code prefixes | 99,441 |
| Invalid ZIP code prefixes | 0 |
| Total field value checks | 198,882 |
| Invalid field values | 0 |
| Validity against specified rules | 100% |

**Data Quality Observations**

- All 27 recognized Brazilian federative units are represented.
- No unexpected state abbreviations were identified.
- All ZIP code prefixes contain exactly five numeric characters.
- The combined state-wise counts match the original collection document count.
- São Paulo accounts for approximately 41.98% of customer records.
- São Paulo, Rio de Janeiro and Minas Gerais collectively account for approximately 66.61% of customer records.

**Business Implications**

Validated geographical attributes support state-wise sales analysis, delivery performance assessment and customer purchasing behaviour analysis.

The observed geographical concentration provides preliminary insights relevant to BP01, BP02, BP04 and BP05.

**Corrective Actions**

No categorical value treatment is required. All 99,441 original documents have been preserved.

**Validation Limitations**

- ZIP code format validity does not establish geographical accuracy.
- Consistency between ZIP code prefixes, cities and states has not been independently verified.
- Customer record counts do not necessarily represent distinct individual customers.
- Distinct customer analysis must use customer_unique_id.

**Final Validation Status: Passed**

**Milestone 5E.2: Completed**

#### 6.3.3 Order Items Collection

**Validation Details**

- Collection: `order_items`
- Fields Validated: `order_item_id`, `price`, `freight_value`
- Expected Document Count: 112,650
- Validated Document Count: 112,650
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Monetary Currency: Brazilian Real (BRL)

**Aggregation Pipeline:** [order_items.json](../validation/value-ranges/order_items.json)

**Aggregation Results:** [order_items-range-results.json](../validation/value-ranges/order_items-range-results.json)

**Numerical Validation Results**

| Field | Minimum | Maximum | Average | Invalid Values |
|---|---:|---:|---:|---:|
| order_item_id | 1 | 21 | Not calculated | 0 |
| price | 0.85 | 6,735.00 | 120.65 | 0 |
| freight_value | 0.00 | 409.68 | 19.99 | 0 |

Monetary averages are rounded to two decimal places for documentation purposes. Original Decimal128 precision is preserved in the exported aggregation results.

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 112,650 |
| Numerical fields validated | 3 |
| Total field value checks | 337,950 |
| Invalid order item IDs | 0 |
| Invalid prices | 0 |
| Invalid freight values | 0 |
| Zero freight values | 383 |
| Total invalid numerical values | 0 |
| Validity against specified rules | 100% |

**Data Quality Observations**

- All order item IDs are positive integers.
- All merchandise prices are greater than zero.
- All freight values are non-negative.
- 383 item records contain zero freight values, representing approximately 0.34% of all item records.
- Zero freight values are acceptable under the approved validation rules.
- No numerical range violations were identified.

**Business Implications**

- The average merchandise price per item is BRL 120.65.
- The average freight value per item is BRL 19.99.
- The average combined merchandise price and freight per item is BRL 140.64.
- The ratio of average freight value to average merchandise price is approximately 16.57%.

These preliminary findings support BP01, BP02 and BP05.

**Corrective Actions**

No numerical value treatment is required. All 112,650 original documents have been preserved.

**Validation Limitations**

- Numerical range validity does not establish the commercial accuracy of individual monetary values.
- High monetary values are not automatically classified as invalid.
- Zero freight values do not independently establish the reason for the absence of freight charges.
- Item-level averages must not be interpreted as average order values.
- Positive order item IDs do not establish sequence continuity within individual orders.
- Financial reconciliation will be assessed separately during Milestone 5I.

**Final Validation Status: Passed**

**Milestone 5E.3: Completed**

#### 6.3.4 Products Collection

**Validation Details**

- Collection: `products`
- Expected Document Count: 32,951
- Validated Document Count: 32,951
- Numerical Fields Validated: 7
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [products.json](../validation/value-ranges/products.json)

**Aggregation Results:** [products-range-results.json](../validation/value-ranges/products-range-results.json)

**Numerical Validation Results**

| Field | Minimum | Maximum | Average | Missing | Valid | Invalid | Zero |
|---|---:|---:|---:|---:|---:|---:|---:|
| product_name_lenght | 5 | 76 | 48.48 | 610 | 32,341 | 0 | 0 |
| product_description_lenght | 4 | 3,992 | 771.50 | 610 | 32,341 | 0 | 0 |
| product_photos_qty | 1 | 20 | 2.19 | 610 | 32,341 | 0 | 0 |
| product_weight_g | 0 | 40,425 | 2,276.47 | 2 | 32,949 | 0 | 4 |
| product_length_cm | 7 | 105 | 30.82 | 2 | 32,949 | 0 | 0 |
| product_height_cm | 2 | 105 | 16.94 | 2 | 32,949 | 0 | 0 |
| product_width_cm | 6 | 118 | 23.20 | 2 | 32,949 | 0 | 0 |

Average values are rounded to two decimal places for documentation purposes. Missing values are excluded from the calculation of numerical averages.

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 32,951 |
| Numerical fields validated | 7 |
| Total field value assessments | 230,657 |
| Missing numerical field occurrences | 1,838 |
| Populated numerical values | 228,819 |
| Valid numerical values | 228,819 |
| Invalid numerical values | 0 |
| Zero product weights | 4 |
| Missing value percentage | 0.80% |
| Validity among populated values | 100% |

**Data Quality Observations**

- All populated numerical attributes satisfy the approved range requirements.
- Missing value counts are consistent with previous BSON validation findings.
- All populated product dimensions are strictly positive.
- Four products have zero recorded weight.
- Zero product weights satisfy the approved non-negative range rule but require further investigation.
- No negative numerical values were detected.

**Business Implications**

Validated product attributes support product-level analysis and logistics-related assessments.

The average recorded product weight is approximately 2.28 kg. However, missing and zero weights must be considered when conducting weight-dependent analysis.

These findings are relevant to BP01, BP02 and BP05.

**Corrective Actions**

- Preserve all 32,951 original product documents.
- Maintain the previously approved missing value treatment strategy.
- Flag zero product weights as potential data quality anomalies.
- Recommend excluding zero and missing weights from analyses requiring strictly positive weights.
- Formalize the anomaly treatment during Milestone 5E.9.

**Validation Limitations**

- Numerical range validity does not establish physical measurement accuracy.
- The reasons for zero product weights remain unverified.
- Missing values are not classified as numerical range violations.
- Product-level averages are not weighted by sales volume.
- Product category translation coverage will be assessed separately during Milestone 5H.

**Final Validation Status: Passed with documented anomalies**

**Milestone 5E.4: Completed**

#### 6.3.5 Sellers Collection

**Validation Details**

- Collection: `sellers`
- Fields Validated: `seller_state`, `seller_zip_code_prefix`
- Expected Document Count: 3,095
- Validated Document Count: 3,095
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [sellers.json](../validation/value-ranges/sellers.json)

**Aggregation Results:** [sellers-range-results.json](../validation/value-ranges/sellers-range-results.json)

**State-wise Distribution**

| State | Seller Count | Validation Status |
|---|---:|---|
| SP | 1,849 | Valid |
| PR | 349 | Valid |
| MG | 244 | Valid |
| SC | 190 | Valid |
| RJ | 171 | Valid |
| RS | 129 | Valid |
| GO | 40 | Valid |
| DF | 30 | Valid |
| ES | 23 | Valid |
| BA | 19 | Valid |
| CE | 13 | Valid |
| PE | 9 | Valid |
| PB | 6 | Valid |
| RN | 5 | Valid |
| MS | 5 | Valid |
| MT | 4 | Valid |
| SE | 2 | Valid |
| RO | 2 | Valid |
| AM | 1 | Valid |
| PA | 1 | Valid |
| MA | 1 | Valid |
| PI | 1 | Valid |
| AC | 1 | Valid |
| **Total** | **3,095** | **Valid** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 3,095 |
| Fields validated | 2 |
| Recognized federative unit categories | 27 |
| Observed state categories | 23 |
| Unrepresented state categories | 4 |
| Valid state abbreviations | 3,095 |
| Invalid state abbreviations | 0 |
| Valid ZIP code prefixes | 3,095 |
| Invalid ZIP code prefixes | 0 |
| Total field value assessments | 6,190 |
| Invalid field values | 0 |
| Validity against specified rules | 100% |

**Data Quality Observations**

- All observed state abbreviations are recognized Brazilian federative unit abbreviations.
- All ZIP code prefixes contain exactly five numeric characters.
- State-wise seller counts reconcile with the original collection document count.
- Sellers are distributed across 23 of the 27 Brazilian federative units.
- AL, AP, RR and TO have no recorded sellers.
- The absence of sellers in these four states does not constitute a data quality violation.

**Business Implications**

- São Paulo accounts for approximately 59.74% of all sellers.
- São Paulo, Paraná and Minas Gerais collectively account for approximately 78.90% of all sellers.
- Seller geographical concentration provides a basis for investigating marketplace distribution and delivery efficiency.

These preliminary findings support BP01, BP02 and BP05.

**Corrective Actions**

No categorical value treatment is required. All 3,095 original seller documents have been preserved.

**Validation Limitations**

- ZIP code format validity does not establish geographical accuracy.
- Consistency between ZIP code prefixes, cities and states has not been independently verified.
- Seller concentration does not necessarily indicate sales concentration.
- Geographical concentration alone does not establish its impact on delivery performance.
- Seller relationships with order items will be validated separately during Milestone 5G.

**Final Validation Status: Passed**

**Milestone 5E.5: Completed**

#### 6.3.6 Order Payments Collection

**Validation Details**

- Collection: `order_payments`
- Fields Validated: `payment_sequential`, `payment_type`, `payment_installments`, `payment_value`
- Expected Document Count: 103,886
- Validated Document Count: 103,886
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Monetary Currency: Brazilian Real (BRL)

**Aggregation Pipeline:** [order_payments.json](../validation/value-ranges/order_payments.json)

**Aggregation Results:** [order_payments-range-results.json](../validation/value-ranges/order_payments-range-results.json)

**Numerical Validation Results**

| Field | Minimum | Maximum | Average | Invalid Values | Zero Values |
|---|---:|---:|---:|---:|---:|
| payment_sequential | 1 | 29 | Not calculated | 0 | 0 |
| payment_installments | 0 | 24 | 2.85 | 0 | 2 |
| payment_value | 0.00 | 13,664.08 | 154.10 | 0 | 9 |

Average values are rounded to two decimal places for documentation purposes. Original monetary precision is preserved in the exported aggregation results.

**Categorical Validation Results**

| Payment Type | Payment Records | Percentage | Validation Status |
|---|---:|---:|---|
| credit_card | 76,795 | 73.922% | Valid |
| boleto | 19,784 | 19.044% | Valid |
| voucher | 5,775 | 5.559% | Valid |
| debit_card | 1,529 | 1.472% | Valid |
| not_defined | 3 | 0.003% | Valid |
| **Total** | **103,886** | **100%** | **Valid** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 103,886 |
| Fields validated | 4 |
| Total field value assessments | 415,544 |
| Invalid payment sequences | 0 |
| Invalid payment installments | 0 |
| Invalid payment values | 0 |
| Unrecognized payment categories | 0 |
| Zero payment installments | 2 |
| Zero payment values | 9 |
| Undefined payment type occurrences | 3 |
| Total anomaly occurrences | 14 |
| Validity against specified rules | 100% |

**Data Quality Observations**

- All payment sequence identifiers are positive integers.
- All payment installment counts and monetary values are non-negative.
- All five recognized payment categories are represented.
- Two payment records contain zero installments.
- Nine payment records contain zero monetary values.
- Three payment records have the recognized but undefined payment category.
- No numerical range or categorical rule violations were detected.
- Anomaly occurrences may overlap within individual documents.

**Business Implications**

- Credit cards account for approximately 73.92% of payment records.
- Boleto is the second most frequently recorded payment method.
- The average recorded payment value is BRL 154.10.
- The average recorded installment count is approximately 2.85.

These preliminary findings support BP01, BP04 and BP05.

**Corrective Actions**

- Preserve all 103,886 original payment documents.
- Flag zero installment and zero payment values for further assessment.
- Recommend excluding zero installments from analyses requiring positive installment counts.
- Retain undefined payment types as a separate category.
- Investigate zero payment values during financial reconciliation.
- Formalize anomaly treatment during Milestone 5E.9.

**Validation Limitations**

- Payment records do not necessarily represent distinct orders.
- Payment method frequency does not represent monetary contribution.
- Average payment value must not be interpreted as average order value.
- The reasons for zero installments, zero payment values and undefined payment methods remain unverified.
- Overlap between anomaly conditions has not been quantified.
- Financial reconciliation will be assessed separately during Milestone 5I.

**Final Validation Status: Passed with documented anomalies**

**Milestone 5E.6: Completed**

#### 6.3.7 Order Reviews Collection

**Validation Details**

- Collection: `order_reviews`
- Field Validated: `review_score`
- Expected Document Count: 99,224
- Validated Document Count: 99,224
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [order_reviews.json](../validation/value-ranges/order_reviews.json)

**Aggregation Results:** [order_reviews-range-results.json](../validation/value-ranges/order_reviews-range-results.json)

**Numerical Validation Results**

| Field | Minimum | Maximum | Average | Invalid Values |
|---|---:|---:|---:|---:|
| review_score | 1 | 5 | 4.0864 | 0 |

**Review Score Distribution**

| Review Score | Review Count | Percentage | Validation Status |
|---|---:|---:|---|
| 1 | 11,424 | 11.51% | Valid |
| 2 | 3,151 | 3.18% | Valid |
| 3 | 8,179 | 8.24% | Valid |
| 4 | 19,142 | 19.29% | Valid |
| 5 | 57,328 | 57.78% | Valid |
| **Total** | **99,224** | **100%** | **Valid** |

**Customer Satisfaction Classification**

| Classification | Rating Criteria | Review Count | Percentage |
|---|---|---:|---:|
| Positive | 4–5 | 76,470 | 77.07% |
| Neutral | 3 | 8,179 | 8.24% |
| Negative | 1–2 | 14,575 | 14.69% |
| **Total** | | **99,224** | **100%** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,224 |
| Numerical fields validated | 1 |
| Total field value assessments | 99,224 |
| Valid review scores | 99,224 |
| Invalid review scores | 0 |
| Observed rating categories | 5 |
| Expected rating categories | 5 |
| Validity against specified rules | 100% |

**Data Quality Observations**

- All review scores are integers between 1 and 5.
- All five permitted rating categories are represented.
- No numerical range violations were identified.
- Rating-wise review counts reconcile with the original collection document count.

**Business Implications**

- The average review score is approximately 4.09 out of 5.
- Five-star reviews account for 57.78% of all review records.
- Positive reviews account for 77.07% of all review records.
- Negative reviews account for 14.69% of all review records.
- The negative review proportion provides a baseline for investigating potential customer satisfaction issues.

These preliminary findings support BP03 and BP05.

**Corrective Actions**

No numerical value treatment is required. All 99,224 original review documents have been preserved.

**Validation Limitations**

- Review records do not necessarily represent distinct orders or customers.
- Positive and negative review percentages are calculated using review records as the denominator.
- Multiple reviews associated with an individual order must be handled appropriately during order-level analysis.
- Review scores alone do not establish the reasons for customer dissatisfaction.
- Associations between delivery performance and customer satisfaction will be investigated during Phase 6.

**Final Validation Status: Passed**

**Milestone 5E.7: Completed**

#### 6.3.8 Product Category Translation Collection

**Validation Details**

- Collection: `product_category_translation`
- Fields Validated: `product_category_name`, `product_category_name_english`
- Expected Document Count: 71
- Validated Document Count: 71
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [product_category_translation.json](../validation/value-ranges/product_category_translation.json)

**Aggregation Results:** [product_category_translation-range-results.json](../validation/value-ranges/product_category_translation-range-results.json)

**Categorical Validation Results**

| Field | Valid Values | Invalid Values | Validity |
|---|---:|---:|---:|
| product_category_name | 71 | 0 | 100% |
| product_category_name_english | 71 | 0 | 100% |
| **Total** | **142** | **0** | **100%** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 71 |
| Categorical fields validated | 2 |
| Total field value assessments | 142 |
| Valid category names | 142 |
| Invalid category names | 0 |
| Documents containing format violations | 0 |
| Validity against specified rules | 100% |

**Data Quality Observations**

- All Portuguese and English category names comply with the specified lowercase naming convention.
- No category naming format violations were detected.
- The invalid category details array is empty.
- All 71 original translation documents have been preserved.

**Business Implications**

- Consistent category naming supports product classification and category-wise business analysis.
- English category labels improve dashboard readability and interpretation.
- The translation collection supports BP01, BP03 and BP05.

**Corrective Actions**

No categorical naming corrections are required. All original category names and translations have been retained.

**Validation Limitations**

- Naming format validation does not establish linguistic translation accuracy.
- Translation coverage across the products collection has not yet been assessed.
- Cross-collection relationships and unmatched product categories will be examined during Milestones 5G and 5H.

**Final Validation Status: Passed**

**Milestone 5E.8: Completed**

### 6.4 Numerical Range and Categorical Value Treatment Decisions

#### 6.4.1 Treatment Strategy

A non-destructive data treatment strategy has been adopted following numerical range and categorical value validation across all eight collections.

All original source documents and field values will be preserved. Unusual values will be handled through metric-specific analytical filtering wherever necessary.

#### 6.4.2 Collection-wise Treatment Decisions

| Collection | Identified Anomalies | Treatment Decision |
|---|---|---|
| orders | None | No treatment required |
| customers | None | No treatment required |
| order_items | None requiring treatment | Retain zero freight values |
| products | 4 zero product weights | Apply analytical filtering |
| sellers | None | No treatment required |
| order_payments | 14 anomaly occurrences | Retain and apply metric-specific treatment |
| order_reviews | None | No treatment required |
| product_category_translation | None | No treatment required |

#### 6.4.3 Products Collection Treatment

Four product records contain zero product weight values.

The following treatment decisions have been adopted:

- Preserve all original product documents.
- Do not replace zero weights with estimated or average values.
- Exclude zero and missing weights from analyses requiring strictly positive product weights.
- Retain affected products for other eligible business analyses.

#### 6.4.4 Order Payments Collection Treatment

| Anomaly | Occurrences | Treatment |
|---|---:|---|
| Zero payment installments | 2 | Exclude from analyses requiring positive installment counts |
| Zero payment values | 9 | Retain and investigate during financial reconciliation |
| Undefined payment type | 3 | Retain as a separate payment category |

All original payment records will be preserved.

The reasons for these unusual values remain unverified. No arbitrary corrections or imputations will be performed.

#### 6.4.5 General Analytical Guidelines

- Preserve original source values.
- Apply metric-specific eligibility filters during aggregation.
- Document exclusions and analytical denominators.
- Distinguish missing values, valid zero values, unusual values and invalid values.
- Avoid excluding entire documents when only individual fields are unsuitable for a particular analysis.
- Investigate zero payment values during Milestone 5I.
- Avoid interpreting anomaly occurrences as distinct affected documents.

#### 6.4.6 Final Treatment Status

| Metric | Result |
|---|---:|
| Collections assessed | 8 |
| Total source documents | 550,759 |
| Collections containing documented anomalies | 2 |
| Total anomaly occurrences | 18 |
| Numerical and categorical rule violations | 0 |
| Source documents modified | 0 |
| Source documents deleted | 0 |
| Source documents retained | 550,759 |
| Data retention rate | 100% |

**Treatment Strategy: Non-destructive retention with analytical filtering**

**Milestone 5E.9: Completed**

### 6.5 Consolidated Numerical Range and Categorical Value Assessment

#### 6.5.1 Collection-wise Validation Summary

| Collection | Documents Assessed | Fields Validated | Field Assessments | Rule Violations | Anomaly Occurrences |
|---|---:|---:|---:|---:|---:|
| orders | 99,441 | 1 | 99,441 | 0 | 0 |
| customers | 99,441 | 2 | 198,882 | 0 | 0 |
| order_items | 112,650 | 3 | 337,950 | 0 | 0 |
| products | 32,951 | 7 | 230,657 | 0 | 4 |
| sellers | 3,095 | 2 | 6,190 | 0 | 0 |
| order_payments | 103,886 | 4 | 415,544 | 0 | 14 |
| order_reviews | 99,224 | 1 | 99,224 | 0 | 0 |
| product_category_translation | 71 | 2 | 142 | 0 | 0 |
| **Total** | **550,759** | **22** | **1,388,030** | **0** | **18** |

#### 6.5.2 Consolidated Validation Metrics

| Metric | Result |
|---|---:|
| Collections assessed | 8 |
| Total documents assessed | 550,759 |
| Numerical and categorical fields assessed | 22 |
| Total field value assessments | 1,388,030 |
| Missing field occurrences within assessed fields | 1,838 |
| Populated field values assessed | 1,386,192 |
| Valid populated field values | 1,386,192 |
| Numerical and categorical rule violations | 0 |
| Validity among populated values | 100% |
| Collections containing documented anomalies | 2 |
| Anomaly occurrences | 18 |
| Source documents modified | 0 |
| Source documents deleted | 0 |
| Data retention rate | 100% |

#### 6.5.3 Key Validation Findings

- All eight collections have completed numerical range and categorical value validation.
- All populated values satisfy the specified validation rules.
- A total of 1,838 missing field occurrences were identified within the seven numerical fields assessed in the products collection.
- Four zero product weights were identified.
- Fourteen anomaly occurrences were identified in the order_payments collection.
- The 383 zero freight values satisfy the approved non-negative freight validation rule.
- All review scores fall within the permitted rating scale of 1–5.
- All product category translation names satisfy the specified naming convention.

#### 6.5.4 Approved Treatment Decisions

- Preserve all 550,759 original source documents.
- Exclude zero and missing product weights from analyses requiring positive weights.
- Exclude zero installments from analyses requiring positive installment counts.
- Retain zero payment values for financial reconciliation.
- Retain undefined payment types as a separate category.
- Retain valid zero freight values.
- Apply metric-specific analytical filtering instead of modifying source data.

#### 6.5.5 Business Implications

The completed validation supports the following business analysis areas:

- BP01 — Sales and Product Performance
- BP02 — Delivery and Operational Efficiency
- BP03 — Customer Satisfaction and Reviews
- BP04 — Customer Purchasing and Retention Behaviour
- BP05 — Integrated Marketplace Performance and Strategic Recommendations

The validated numerical and categorical fields provide a foundation for subsequent business analysis, subject to the remaining data-quality assessments.

#### 6.5.6 Reproducibility

All validation pipelines and their actual execution results are maintained in the following repository directory:

[ Numerical Range and Categorical Value Validation](../validation/value-ranges/)

The aggregation pipelines were executed using MongoDB Compass and did not modify stored source documents.

#### 6.5.7 Validation Limitations

- Validation confirms compliance with specified rules rather than absolute data accuracy.
- Missing values are assessed separately from numerical and categorical rule violations.
- The 18 anomaly occurrences do not necessarily represent 18 distinct documents.
- Category naming consistency does not establish translation accuracy.
- Timestamp consistency, cross-collection relationships, translation coverage and financial reconciliation remain pending.

#### 6.5.8 Final Validation Status

| Assessment | Status |
|---|---|
| Numerical range validation | Completed |
| Categorical value validation | Completed |
| Anomaly identification | Completed |
| Treatment decisions | Approved |
| Validation documentation | Completed |
| Source data preservation | 100% |

**Final Validation Status: Passed with documented missing values and anomalies**

**Milestone 5E: Completed**

## 7. Timestamp Consistency Validation

### 7.1 Validation Objectives

- Validate timestamp ranges against the expected historical dataset period.
- Identify chronological inconsistencies between related timestamps.
- Assess consistency between order statuses and timestamp availability.
- Distinguish missing timestamps from chronological violations.
- Establish reliable timestamp eligibility rules for business analysis.
- Preserve all original source documents.

### 7.2 Validation Methodology

Timestamp validation is performed using read-only aggregation pipelines in MongoDB Compass.

The assessment covers eight timestamp fields across three collections:

| Collection | Documents | Timestamp Fields |
|---|---:|---:|
| orders | 99,441 | 5 |
| order_items | 112,650 | 1 |
| order_reviews | 99,224 | 2 |
| **Total** | **311,315** | **8** |

Previously validated BSON Date types and missing value findings are used as the foundation for timestamp consistency assessment.

Missing timestamps and chronological violations will be reported separately. UTC-based BSON date boundaries are used for calendar range validation.

All aggregation pipelines and execution results are maintained in the [Timestamp Consistency Validation](../validation/timestamp-consistency/) directory.

### 7.3 Timestamp Validation Findings

#### 7.3.1 Orders Collection — Purchase Timestamp Range

**Validation Details**

- Collection: `orders`
- Field Validated: `order_purchase_timestamp`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Expected Historical Period: 2016–2018

**Aggregation Pipeline:** [orders-purchase-timestamp.json](../validation/timestamp-consistency/orders-purchase-timestamp.json)

**Aggregation Results:** [orders-purchase-timestamp-results.json](../validation/timestamp-consistency/orders-purchase-timestamp-results.json)

**Validation Results**

| Metric | Result |
|---|---|
| Total documents assessed | 99,441 |
| Earliest purchase timestamp | 2016-09-04T15:45:19.000Z |
| Latest purchase timestamp | 2018-10-17T12:00:18.000Z |
| Valid purchase timestamps | 99,441 |
| Invalid purchase timestamps | 0 |
| Missing purchase timestamps (previously validated) | 0 |
| Validity against specified rules | 100% |

**Year-wise Order Distribution**

| Purchase Year | Total Orders | Percentage |
|---|---:|---:|
| 2016 | 329 | 0.33% |
| 2017 | 45,102 | 45.36% |
| 2018 | 54,010 | 54.31% |
| **Total** | **99,441** | **100%** |

**Data Quality Observations**

- All purchase timestamps fall within the expected historical period.
- No purchase timestamp range violations were detected.
- Year-wise order counts reconcile with the collection document count.
- The observed purchase timestamp range extends from 4 September 2016 to 17 October 2018.

**Business Implications**

- Purchase timestamps provide a foundation for monthly and yearly order trend analysis.
- The validated field supports sales trends, delivery duration and customer purchasing behaviour analysis.
- These findings support BP01, BP02, BP04 and BP05.

**Corrective Actions**

No purchase timestamp range corrections are required. All original source documents have been preserved.

**Validation Limitations**

- The original source timezone remains unverified.
- Calendar boundaries are based on stored UTC BSON dates.
- The dataset contains partial-year coverage for 2016 and 2018.
- Annual order counts should not be interpreted as directly comparable full-year growth rates.
- Consistency with other order lifecycle timestamps remains subject to subsequent validation.

**Final Validation Status: Passed**

**Milestone 5F.1: Completed**

#### 7.3.2 Orders Collection — Purchase and Approval Timestamp Consistency

**Validation Details**

- Collection: `orders`
- Fields Validated: `order_purchase_timestamp`, `order_approved_at`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Validation Rule: Approval timestamp must be greater than or equal to the purchase timestamp.

**Aggregation Pipeline:** [orders-approval-consistency.json](../validation/timestamp-consistency/orders-approval-consistency.json)

**Aggregation Results:** [orders-approval-consistency-results.json](../validation/timestamp-consistency/orders-approval-consistency-results.json)

**Validation Results**

| Validation Status | Order Count | Percentage |
|---|---:|---:|
| Valid Sequence | 99,281 | 99.84% |
| Invalid Sequence | 0 | 0.00% |
| Missing Approval Timestamp | 160 | 0.16% |
| **Total** | **99,441** | **100%** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,441 |
| Eligible timestamp comparisons | 99,281 |
| Valid chronological sequences | 99,281 |
| Invalid chronological sequences | 0 |
| Missing approval timestamps | 160 |
| Timestamp comparison eligibility | 99.84% |
| Validity among eligible comparisons | 100% |

**Data Quality Observations**

- All available approval timestamps occur at or after their corresponding purchase timestamps.
- No chronological violations were detected.
- The missing approval timestamp count matches the previously completed BSON validation.
- Missing timestamps are classified separately from invalid chronological sequences.
- All validation category counts reconcile with the original collection document count.

**Business Implications**

- Eligible timestamps support order approval duration analysis.
- The validated chronological relationship provides a foundation for order processing efficiency assessment.
- These findings primarily support BP02 and BP05.

**Corrective Actions**

- Preserve all 99,441 original order documents.
- Exclude the 160 orders with missing approval timestamps from calculations requiring approval timestamps.
- Retain affected orders for other eligible business analyses.
- Formalize timestamp treatment decisions during Milestone 5F.9.

**Validation Limitations**

- The reasons for missing approval timestamps remain unverified.
- Chronological validity does not establish operational efficiency.
- Approval duration has not yet been calculated.
- Consistency with carrier and customer delivery timestamps remains subject to subsequent validation.

**Final Validation Status: Passed with documented missing timestamps**

**Milestone 5F.2: Completed**

#### 7.3.3 Orders Collection — Approval and Carrier Timestamp Consistency

**Validation Details**

- Collection: `orders`
- Fields Validated: `order_approved_at`, `order_delivered_carrier_date`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Validation Rule: Carrier handover timestamp must be greater than or equal to the order approval timestamp.

**Aggregation Pipeline:** [orders-carrier-consistency.json](../validation/timestamp-consistency/orders-carrier-consistency.json)

**Aggregation Results:** [orders-carrier-consistency-results.json](../validation/timestamp-consistency/orders-carrier-consistency-results.json)

**Validation Results**

| Validation Status | Order Count | Percentage |
|---|---:|---:|
| Valid Sequence | 96,285 | 96.83% |
| Invalid Sequence | 1,359 | 1.37% |
| Missing Carrier Timestamp | 1,637 | 1.65% |
| Missing Approval Timestamp | 14 | 0.01% |
| Both Timestamps Missing | 146 | 0.15% |
| **Total** | **99,441** | **100%** |

Percentages are rounded independently.

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,441 |
| Eligible timestamp comparisons | 97,644 |
| Valid chronological sequences | 96,285 |
| Invalid chronological sequences | 1,359 |
| Orders with at least one missing timestamp | 1,797 |
| Validity among eligible comparisons | 98.61% |
| Violation rate among eligible comparisons | 1.39% |

**Data Quality Observations**

- A total of 1,359 orders contain carrier handover timestamps preceding their corresponding approval timestamps.
- All missing timestamp counts reconcile with the previously completed BSON validation.
- Missing timestamp categories are mutually exclusive.
- All validation category counts reconcile with the original collection document count.
- The underlying causes of chronological inconsistencies remain unverified.

**Business Implications**

- Invalid chronological sequences may produce negative approval-to-carrier durations.
- Including such sequences in duration calculations could distort operational performance metrics.
- Timestamp eligibility filters are necessary for reliable order processing efficiency analysis.
- These findings primarily support BP02 and BP05.

**Proposed Corrective Actions**

- Preserve all 99,441 original order documents.
- Exclude the 1,359 invalid sequences from approval-to-carrier duration calculations.
- Exclude the 1,797 orders with missing timestamps from calculations requiring both timestamps.
- Retain affected orders for other eligible business analyses.
- Finalize timestamp treatment decisions during Milestone 5F.9.

**Validation Limitations**

- The causes of chronological violations have not been established.
- The magnitude of individual chronological violations has not been assessed.
- Chronological violations do not independently establish operational failure.
- Consistency with customer delivery timestamps remains subject to subsequent validation.

**Final Validation Status: Completed with documented chronological anomalies and missing timestamps**

**Milestone 5F.3: Completed**

#### 7.3.4 Orders Collection — Carrier and Customer Delivery Timestamp Consistency

**Validation Details**

- Collection: `orders`
- Fields Validated: `order_delivered_carrier_date`, `order_delivered_customer_date`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Validation Rule: Customer delivery timestamp must be greater than or equal to the carrier handover timestamp.

**Aggregation Pipeline:** [orders-delivery-consistency.json](../validation/timestamp-consistency/orders-delivery-consistency.json)

**Aggregation Results:** [orders-delivery-consistency-results.json](../validation/timestamp-consistency/orders-delivery-consistency-results.json)

**Validation Results**

| Validation Status | Order Count | Percentage |
|---|---:|---:|
| Valid Sequence | 96,452 | 96.994% |
| Invalid Sequence | 23 | 0.023% |
| Both Timestamps Missing | 1,782 | 1.792% |
| Missing Customer Delivery Timestamp | 1,183 | 1.190% |
| Missing Carrier Timestamp | 1 | 0.001% |
| **Total** | **99,441** | **100%** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,441 |
| Eligible timestamp comparisons | 96,475 |
| Valid chronological sequences | 96,452 |
| Invalid chronological sequences | 23 |
| Orders with at least one missing timestamp | 2,966 |
| Validity among eligible comparisons | 99.98% |
| Violation rate among eligible comparisons | 0.02% |

**Data Quality Observations**

- A total of 23 orders contain customer delivery timestamps preceding their corresponding carrier handover timestamps.
- All missing timestamp counts reconcile with the previously completed BSON validation.
- Missing timestamp categories are mutually exclusive.
- All validation category counts reconcile with the original collection document count.
- The underlying causes of chronological inconsistencies remain unverified.

**Business Implications**

- Invalid chronological sequences may produce negative carrier-to-customer delivery durations.
- Including invalid sequences could distort logistics performance metrics.
- Appropriate timestamp eligibility filters are necessary for reliable delivery duration analysis.
- These findings primarily support BP02 and BP05.

**Proposed Corrective Actions**

- Preserve all 99,441 original order documents.
- Exclude the 23 invalid sequences from carrier-to-customer delivery duration calculations.
- Exclude the 2,966 orders with missing timestamps from calculations requiring both timestamps.
- Retain affected orders for other eligible business analyses.
- Finalize timestamp treatment decisions during Milestone 5F.9.

**Validation Limitations**

- The underlying causes and magnitude of chronological violations remain unverified.
- Potential overlap with anomalies identified during Milestone 5F.3 has not been assessed.
- Chronological validity does not establish delivery efficiency or on-time delivery performance.
- Purchase-to-customer delivery consistency requires separate validation.

**Final Validation Status: Completed with documented chronological anomalies and missing timestamps**

**Milestone 5F.4: Completed**

#### 7.3.5 Orders Collection — Estimated Delivery Date Consistency

**Validation Details**

- Collection: `orders`
- Fields Validated: `order_purchase_timestamp`, `order_estimated_delivery_date`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Validation Rule: Estimated delivery calendar date must be greater than or equal to the purchase calendar date.
- Calendar Timezone: UTC

**Aggregation Pipeline:** [orders-estimated-delivery-consistency.json](../validation/timestamp-consistency/orders-estimated-delivery-consistency.json)

**Aggregation Results:** [orders-estimated-delivery-consistency-results.json](../validation/timestamp-consistency/orders-estimated-delivery-consistency-results.json)

**Validation Results**

| Validation Status | Order Count | Percentage |
|---|---:|---:|
| Valid Sequence | 99,441 | 100% |
| Invalid Sequence | 0 | 0% |
| **Total** | **99,441** | **100%** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,441 |
| Eligible timestamp comparisons | 99,441 |
| Valid chronological sequences | 99,441 |
| Invalid chronological sequences | 0 |
| Missing purchase timestamps (previously validated) | 0 |
| Missing estimated delivery dates (previously validated) | 0 |
| Timestamp comparison eligibility | 100% |
| Validity among eligible comparisons | 100% |

**Data Quality Observations**

- All estimated delivery calendar dates occur on or after their corresponding purchase calendar dates.
- No chronological violations were detected.
- Calendar date comparisons were performed using the `$dateTrunc` aggregation operator.
- Same-day estimated deliveries are considered valid.
- All validation results reconcile with the original collection document count.

**Business Implications**

- Validated timestamps support expected delivery lead time calculations.
- The results provide a foundation for subsequent delivery performance analysis.
- Estimated delivery dates can be used as reference dates when assessing actual delivery performance, subject to actual delivery timestamp eligibility.
- These findings primarily support BP02 and BP05.

**Corrective Actions**

No corrective actions are required for estimated delivery date consistency. All 99,441 original order documents have been preserved.

**Validation Limitations**

- The original source timezone remains unverified.
- Calendar date comparisons are based on stored UTC BSON dates.
- Chronological validity does not establish the accuracy of estimated delivery dates.
- Actual delivery delays and on-time delivery performance have not yet been assessed.
- Purchase-to-customer delivery timestamp consistency requires separate validation.

**Final Validation Status: Passed**

**Milestone 5F.5: Completed**

#### 7.3.6 Orders Collection — Status and Timestamp Consistency

**Validation Details**

- Collection: `orders`
- Fields Validated: `order_status`, `order_purchase_timestamp`, `order_delivered_customer_date`
- Expected Document Count: 99,441
- Validated Document Count: 99,441
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Validation Rules**

- Delivered orders should contain customer delivery timestamps.
- Orders with statuses other than delivered should not contain customer delivery timestamps under the specified consistency rule.
- Customer delivery timestamps must be greater than or equal to their corresponding purchase timestamps.

**Aggregation Pipeline:** [orders-status-timestamp-consistency.json](../validation/timestamp-consistency/orders-status-timestamp-consistency.json)

**Aggregation Results:** [orders-status-timestamp-consistency-results.json](../validation/timestamp-consistency/orders-status-timestamp-consistency-results.json)

**A. Status and Timestamp Consistency Results**

| Order Status | Consistent Orders | Inconsistent Orders | Total Orders |
|---|---:|---:|---:|
| delivered | 96,470 | 8 | 96,478 |
| shipped | 1,107 | 0 | 1,107 |
| canceled | 619 | 6 | 625 |
| unavailable | 609 | 0 | 609 |
| invoiced | 314 | 0 | 314 |
| processing | 301 | 0 | 301 |
| created | 5 | 0 | 5 |
| approved | 2 | 0 | 2 |
| **Total** | **99,427** | **14** | **99,441** |

**B. Purchase-to-Delivery Timestamp Consistency Results**

| Validation Status | Order Count | Percentage |
|---|---:|---:|
| Valid Sequence | 96,476 | 97.02% |
| Invalid Sequence | 0 | 0.00% |
| Missing Customer Delivery Timestamp | 2,965 | 2.98% |
| **Total** | **99,441** | **100%** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,441 |
| Status-timestamp consistent orders | 99,427 |
| Status-timestamp inconsistent orders | 14 |
| Delivered orders with missing delivery timestamps | 8 |
| Canceled orders with available delivery timestamps | 6 |
| Status-timestamp consistency rate | 99.986% |
| Status-timestamp inconsistency rate | 0.014% |
| Eligible purchase-to-delivery comparisons | 96,476 |
| Valid purchase-to-delivery sequences | 96,476 |
| Invalid purchase-to-delivery sequences | 0 |
| Validity among eligible chronological comparisons | 100% |
| Delivered orders with valid purchase and delivery timestamps | 96,470 |

**Data Quality Observations**

- Eight delivered orders contain missing customer delivery timestamps.
- Six canceled orders contain available customer delivery timestamps.
- No purchase-to-delivery chronological violations were detected.
- Missing customer delivery timestamp counts reconcile with previously completed BSON validation.
- Order status counts reconcile with previously completed categorical value validation.
- Both independent validation assessments reconcile with the original collection document count.

**Business Implications**

- Status-timestamp eligibility filters are necessary for reliable delivered-order performance analysis.
- A preliminary population of 96,470 delivered orders satisfies delivery timestamp availability and purchase-to-delivery chronology requirements.
- Validated timestamps support purchase-to-delivery duration calculations.
- These findings primarily support BP02, BP03 and BP05.

**Proposed Corrective Actions**

- Preserve all 99,441 original order documents.
- Exclude the eight delivered orders with missing delivery timestamps from delivery duration and on-time delivery calculations.
- Exclude the six canceled orders with available delivery timestamps from delivered-order performance metrics.
- Retain affected orders for other eligible business analyses.
- Do not automatically modify order statuses or timestamps.
- Finalize timestamp treatment decisions during Milestone 5F.9.

**Validation Limitations**

- The underlying causes of status-timestamp inconsistencies remain unverified.
- Status-timestamp inconsistencies represent investigation flags rather than confirmed source data errors.
- Potential overlap with previously identified chronological anomalies has not been assessed.
- The preliminary eligible population may require additional metric-specific filters.
- Actual delivery delays and on-time delivery performance have not yet been calculated.

**Final Validation Status: Completed with documented status-timestamp anomalies**

**Milestone 5F.6: Completed**

#### 7.3.7 Order Items Collection — Shipping Limit Date Validation

**Validation Details**

- Collection: `order_items`
- Field Validated: `shipping_limit_date`
- Expected Document Count: 112,650
- Validated Document Count: 112,650
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Expected Date Range: 2016–2018 (UTC)
- Validation Rule: Shipping deadlines outside the expected dataset period are flagged for investigation.

**Aggregation Pipeline:** [order-items-shipping-limit-date.json](../validation/timestamp-consistency/order-items-shipping-limit-date.json)

**Aggregation Results:** [order-items-shipping-limit-date-results.json](../validation/timestamp-consistency/order-items-shipping-limit-date-results.json)

**Validation Results**

| Metric | Result |
|---|---|
| Total documents assessed | 112,650 |
| Earliest shipping limit date | 2016-09-18T18:45:34.000Z |
| Latest shipping limit date | 2020-04-09T17:05:08.000Z |
| Dates within expected range | 112,646 |
| Dates outside expected range | 4 |
| Missing timestamps (previously validated) | 0 |
| Range compliance rate | 99.996% |
| Out-of-range occurrence rate | 0.004% |

**Year-wise Distribution**

| Calendar Year | Order Items | Percentage |
|---|---:|---:|
| 2016 | 370 | 0.328% |
| 2017 | 49,765 | 44.177% |
| 2018 | 62,511 | 55.491% |
| 2019 | 0 | 0.000% |
| 2020 | 4 | 0.004% |
| **Total** | **112,650** | **100%** |

**Data Quality Observations**

- Four order item records contain shipping deadlines outside the expected dataset period.
- All four out-of-range timestamps occur in 2020.
- No shipping deadlines occur in 2019.
- All year-wise document counts reconcile with the original collection document count.
- The underlying causes of the out-of-range timestamps remain unverified.

**Business Implications**

- Unusually distant shipping deadlines may distort shipping lead time and deadline compliance metrics.
- Appropriate eligibility filters are necessary for reliable shipping performance analysis.
- Shipping limit dates represent deadlines rather than actual shipment timestamps.
- These findings primarily support BP02 and BP05.

**Proposed Corrective Actions**

- Preserve all 112,650 original order item documents.
- Flag the four out-of-range shipping deadlines for investigation.
- Provisionally exclude affected records from shipping deadline-based performance calculations.
- Investigate corresponding order timestamps during Milestone 5G.
- Retain affected records for other eligible business analyses.
- Finalize timestamp treatment decisions during Milestone 5F.9.

**Validation Limitations**

- The expected 2016–2018 date range is a screening criterion rather than a strict business constraint.
- Out-of-range timestamps are not automatically classified as confirmed data errors.
- Four affected order item records do not necessarily represent four distinct orders.
- Comparisons against purchase, approval and carrier timestamps require cross-collection validation.
- Actual shipping deadline compliance has not yet been assessed.
- Year-wise shipping deadline counts do not represent annual sales growth.

**Final Validation Status: Completed with four documented date-range anomalies**

**Milestone 5F.7: Completed**

#### 7.3.8 Order Reviews Collection — Creation and Answer Timestamp Consistency

**Validation Details**

- Collection: `order_reviews`
- Fields Validated: `review_creation_date`, `review_answer_timestamp`
- Expected Document Count: 99,224
- Validated Document Count: 99,224
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Validation Rule: Review answer timestamp must be greater than or equal to the review creation timestamp.

**Aggregation Pipeline:** [order-reviews-timestamp-consistency.json](../validation/timestamp-consistency/order-reviews-timestamp-consistency.json)

**Aggregation Results:** [order-reviews-timestamp-consistency-results.json](../validation/timestamp-consistency/order-reviews-timestamp-consistency-results.json)

**Validation Results**

| Validation Status | Review Count | Percentage |
|---|---:|---:|
| Valid Sequence | 99,224 | 100% |
| Invalid Sequence | 0 | 0% |
| **Total** | **99,224** | **100%** |

**Consolidated Validation Summary**

| Metric | Result |
|---|---:|
| Total documents assessed | 99,224 |
| Eligible timestamp comparisons | 99,224 |
| Valid chronological sequences | 99,224 |
| Invalid chronological sequences | 0 |
| Missing creation timestamps (previously validated) | 0 |
| Missing answer timestamps (previously validated) | 0 |
| Timestamp comparison eligibility | 100% |
| Chronological validity rate | 100% |

**Data Quality Observations**

- All review answer timestamps occur at or after their corresponding review creation timestamps.
- No chronological violations were detected.
- All validation results reconcile with the original collection document count.
- Timestamp completeness and BSON data types were previously verified during Milestone 5B.7.

**Business Implications**

- Validated timestamps support review response duration calculations.
- Chronological consistency provides a reliable foundation for review response time analysis.
- These findings primarily support BP03 and BP05.

**Corrective Actions**

No corrective actions are required for review timestamp consistency. All 99,224 original review documents have been preserved.

**Validation Limitations**

- Chronological consistency does not establish the accuracy of individual timestamps.
- Review creation dates have not been compared against corresponding order delivery dates.
- Review records do not necessarily represent distinct orders or customers.
- Review response durations and their relationship with customer satisfaction have not yet been analysed.

**Final Validation Status: Passed**

**Milestone 5F.8: Completed**

### 7.4 Timestamp Anomaly Treatment Decisions

#### 7.4.1 Treatment Strategy

A non-destructive, metric-specific data treatment strategy has been adopted to preserve source data integrity while ensuring reliable business analysis.

All original documents and timestamp values will be retained. Analytical eligibility filters will be applied through MongoDB aggregation pipelines wherever necessary.

#### 7.4.2 Approved Treatment Decisions

| Identified Issue | Occurrences | Treatment Decision |
|---|---:|---|
| Missing order approval timestamps | 160 | Exclude from metrics requiring approval timestamps |
| Missing carrier handover timestamps | 1,783 | Exclude from metrics requiring carrier timestamps |
| Missing customer delivery timestamps | 2,965 | Exclude from metrics requiring actual delivery timestamps |
| Approval-to-carrier chronological violations | 1,359 | Exclude from approval-to-carrier duration calculations |
| Carrier-to-customer chronological violations | 23 | Exclude from carrier-to-customer duration calculations |
| Delivered orders with missing delivery timestamps | 8 | Exclude from delivery duration and on-time delivery calculations |
| Canceled orders with available delivery timestamps | 6 | Exclude from delivered-order performance metrics |
| Shipping deadlines outside the expected date range | 4 | Provisionally exclude from shipping deadline-based metrics and investigate during Milestone 5G |
| Review timestamp chronological violations | 0 | No corrective action required |

#### 7.4.3 Analytical Eligibility Rules

| Business Metric | Eligibility Requirement |
|---|---|
| Purchase-to-approval duration | Both timestamps available and chronologically valid |
| Approval-to-carrier duration | Both timestamps available and chronologically valid |
| Carrier-to-customer duration | Delivered status, both timestamps available and chronologically valid |
| Purchase-to-delivery duration | Delivered status, available delivery timestamp and valid chronological sequence |
| Expected delivery lead time | Valid purchase and estimated delivery calendar dates |
| On-time delivery rate | Delivered status, valid purchase-to-delivery sequence and available estimated delivery date |
| Shipping deadline compliance | Valid shipping deadline and corresponding carrier timestamp, subject to cross-collection validation |
| Review response duration | Valid review creation and answer timestamps |

Actual and estimated delivery dates will be compared at calendar-day granularity using UTC for on-time delivery classification.

#### 7.4.4 Preliminary Analytical Populations

| Metric | Eligible Records |
|---|---:|
| Purchase-to-approval chronological comparisons | 99,281 |
| Valid approval-to-carrier chronological comparisons | 96,285 |
| Valid carrier-to-customer chronological comparisons | 96,452 |
| Expected delivery lead time | 99,441 |
| Delivered orders with valid purchase-to-delivery sequences | 96,470 |
| Shipping deadlines within expected date range | 112,646 |
| Review response duration | 99,224 |

These populations represent preliminary timestamp eligibility. Additional status, relationship and business-specific filters may reduce the final analytical populations.

#### 7.4.5 Data Preservation Summary

| Metric | Result |
|---|---:|
| Total source documents | 550,759 |
| Missing timestamp field occurrences | 4,908 |
| Chronological violation occurrences | 1,382 |
| Status-timestamp anomaly occurrences | 14 |
| Shipping deadline range anomaly occurrences | 4 |
| Total anomaly occurrences excluding missing fields | 1,400 |
| Documents modified | 0 |
| Documents deleted | 0 |
| Documents preserved | 550,759 |

#### 7.4.6 Treatment Limitations

- Anomaly occurrences may overlap across validation rules.
- Missing timestamp occurrences do not represent distinct affected orders.
- Status-timestamp inconsistencies and out-of-range shipping deadlines remain investigation flags rather than confirmed source errors.
- Missing timestamps will not be imputed.
- The original source timezone remains unverified.
- Cross-collection timestamp relationships require further validation.
- Metric-specific exclusions must be documented alongside analytical results.

**Final Treatment Strategy: Non-destructive, metric-specific analytical filtering**

**Milestone 5F.9: Completed**

### 7.5 Consolidated Timestamp Consistency Assessment

#### 7.5.1 Validation Coverage

| Collection | Documents | Timestamp Fields | Field Occurrences | Missing | Populated |
|---|---:|---:|---:|---:|---:|
| orders | 99,441 | 5 | 497,205 | 4,908 | 492,297 |
| order_items | 112,650 | 1 | 112,650 | 0 | 112,650 |
| order_reviews | 99,224 | 2 | 198,448 | 0 | 198,448 |
| **Total** | **311,315** | **8** | **808,303** | **4,908** | **803,395** |

All three timestamp-bearing collections have been assessed. The remaining five collections contain no source timestamp fields.

#### 7.5.2 Consolidated Validation Results

| Validation Rule | Eligible Assessments | Valid | Anomalies | Ineligible |
|---|---:|---:|---:|---:|
| Purchase timestamp range | 99,441 | 99,441 | 0 | 0 |
| Purchase-to-approval consistency | 99,281 | 99,281 | 0 | 160 |
| Approval-to-carrier consistency | 97,644 | 96,285 | 1,359 | 1,797 |
| Carrier-to-customer consistency | 96,475 | 96,452 | 23 | 2,966 |
| Estimated delivery date consistency | 99,441 | 99,441 | 0 | 0 |
| Status-timestamp consistency | 99,441 | 99,427 | 14 | 0 |
| Purchase-to-delivery consistency | 96,476 | 96,476 | 0 | 2,965 |
| Shipping limit date range | 112,650 | 112,646 | 4 | 0 |
| Review timestamp consistency | 99,224 | 99,224 | 0 | 0 |
| **Total** | **900,073** | **898,673** | **1,400** | **7,888** |

The nine validation rules were executed through eight aggregation pipelines. Assessment counts represent repeated rule-level evaluations rather than distinct documents.

#### 7.5.3 Consolidated Quality Indicators

| Metric | Result |
|---|---:|
| Applicable collections validated | 3 of 3 |
| Documents covered | 311,315 |
| Timestamp fields covered | 8 of 8 |
| Timestamp field occurrences | 808,303 |
| Populated timestamp occurrences | 803,395 |
| Missing timestamp occurrences | 4,908 |
| Timestamp completeness rate | 99.39% |
| Total rule-level assessments | 907,961 |
| Eligible rule-level assessments | 900,073 |
| Assessments satisfying validation rules | 898,673 |
| Anomaly occurrences | 1,400 |
| Rule compliance among eligible assessments | 99.84% |

#### 7.5.4 Consolidated Anomaly Summary

| Anomaly Category | Occurrences |
|---|---:|
| Chronological violations | 1,382 |
| Status-timestamp inconsistencies | 14 |
| Shipping deadline range anomalies | 4 |
| **Total** | **1,400** |

Anomaly occurrences may overlap across validation rules and must not be interpreted as distinct affected documents.

Missing timestamp field occurrences were previously documented during missing value assessment and are not additional missing values.

#### 7.5.5 Approved Treatment Strategy

- Preserve all original source documents and timestamp values.
- Apply metric-specific eligibility filters during business analysis.
- Exclude invalid chronological sequences from corresponding duration calculations.
- Exclude orders without required timestamps from applicable delivery performance metrics.
- Provisionally exclude four out-of-range shipping deadlines from deadline-based metrics.
- Investigate cross-collection timestamp relationships during Milestone 5G.
- Avoid arbitrary timestamp imputation or modification.

#### 7.5.6 Data Preservation Summary

| Metric | Result |
|---|---:|
| Original dataset documents | 550,759 |
| Documents modified | 0 |
| Documents deleted | 0 |
| Documents preserved | 550,759 |
| Source document preservation rate | 100% |

#### 7.5.7 Validation Limitations

- Timestamp consistency does not establish absolute timestamp accuracy.
- The original source timezone remains unverified.
- Anomaly counts may overlap across validation rules.
- Rule-level compliance is not equivalent to document-level validity.
- Cross-collection timestamp relationships remain subject to validation.
- Final analytical populations depend on metric-specific eligibility requirements.

#### 7.5.8 Milestone Completion

Timestamp consistency validation has been completed across all three applicable collections using MongoDB Compass.

All identified missing timestamps, chronological violations, status-timestamp inconsistencies and date-range anomalies have been documented. Non-destructive treatment decisions have been approved.

**Final Validation Status: Completed with documented missing timestamps and anomalies**

**Milestone 5F — Timestamp Consistency Validation: Completed**

**Next Milestone: 5G — Cross-Collection Relationship Validation**

## 8. Cross-Collection Relationship Validation

### 8.1 Validation Objectives

Cross-collection relationship validation was intended to assess referential integrity, matching records, unmatched records and relationship cardinality across the MongoDB collections.

### 8.2 Expected Logical Relationships

| Source Collection | Target Collection | Joining Field | Expected Relationship |
|---|---|---|---|
| orders | customers | customer_id | One-to-one |
| order_items | orders | order_id | Many-to-one |
| order_items | products | product_id | Many-to-one |
| order_items | sellers | seller_id | Many-to-one |
| order_payments | orders | order_id | Many-to-one |
| order_reviews | orders | order_id | Many-to-one |

### 8.3 Execution Limitations

An attempt was made to validate the relationship between the orders and customers collections using the MongoDB `$lookup` aggregation operator.

The aggregation exceeded the permitted execution time and did not produce complete validation results.

Considering the project submission timeline, comprehensive cross-collection relationship validation has been deferred.

### 8.4 Approved Scope Revision

- Retain the documented expected logical relationships.
- Preserve all original source documents.
- Assess relationship coverage wherever feasible during business analysis.
- Document unmatched records and analytical exclusions wherever identified.
- Avoid claiming that cross-collection referential integrity has been established.
- Defer cross-collection timestamp consistency validation.

### 8.5 Validation Limitations

- Actual relationship cardinalities remain unverified.
- Unmatched records may exist across collections.
- Cross-collection analysis may encounter execution time constraints.
- Business metrics involving multiple collections require appropriate join coverage and eligibility checks.

**Final Validation Status: Deferred due to execution time and project timeline constraints**

**Milestone 5G: Deferred**

**Next Milestone: 5H — Product Category Translation Coverage**

## 9. Product Category Translation Coverage

### 9.1 Validation Objectives

- Assess English category translation availability.
- Identify untranslated Portuguese product categories.
- Quantify products affected by missing categories and unavailable translations.
- Establish category-level analytical eligibility.

### 9.2 Validation Methodology

The products collection was grouped by product_category_name before performing a lookup against the product_category_translation collection.

This optimized approach reduced the lookup input from 32,951 product documents to 74 category groups, including one missing-category group.

The validation was performed using a read-only aggregation pipeline in MongoDB Compass.

### 9.3 Product Category Translation Coverage Findings

#### 9.3.1 Validation Details

- Source Collection: `products`
- Target Collection: `product_category_translation`
- Joining Field: `product_category_name`
- Expected Document Count: 32,951
- Validated Document Count: 32,951
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass

**Aggregation Pipeline:** [products-translation-coverage.json](../validation/translation-coverage/products-translation-coverage.json)

**Aggregation Results:** [products-translation-coverage-results.json](../validation/translation-coverage/products-translation-coverage-results.json)

#### 9.3.2 Validation Results

| Translation Status | Category Groups | Products | Percentage |
|---|---:|---:|---:|
| Translation Available | 71 | 32,328 | 98.11% |
| Missing Category | 1 | 610 | 1.85% |
| Translation Unavailable | 2 | 13 | 0.04% |
| Multiple Translations | 0 | 0 | 0.00% |
| **Total** | **74** | **32,951** | **100%** |

#### 9.3.3 Untranslated Categories

| Portuguese Category | Products |
|---|---:|
| portateis_cozinha_e_preparadores_de_alimentos | 10 |
| pc_gamer | 3 |
| **Total** | **13** |

#### 9.3.4 Consolidated Validation Summary

| Metric | Result |
|---|---:|
| Total products assessed | 32,951 |
| Products with populated categories | 32,341 |
| Products with available translations | 32,328 |
| Products with missing categories | 610 |
| Products with untranslated categories | 13 |
| Distinct populated categories | 73 |
| Translated categories | 71 |
| Untranslated categories | 2 |
| Multiple translation matches | 0 |
| Overall product translation coverage | 98.11% |
| Category-level translation coverage | 97.26% |
| Translation coverage among products with populated categories | 99.96% |

#### 9.3.5 Data Quality Observations

- All product documents were accounted for.
- Two populated Portuguese categories have no corresponding English translation.
- Missing category occurrences reconcile with the previously completed missing value assessment.
- No multiple translation matches were detected.
- The optimized aggregation pipeline executed successfully.

#### 9.3.6 Business Implications

- English category labels are available for most products.
- Missing and untranslated categories require appropriate analytical labels.
- Products without translations should not be automatically excluded from sales or customer satisfaction analysis.
- These findings primarily support BP01, BP03 and BP05.

#### 9.3.7 Validation Limitations

- Product-level translation coverage does not represent sales-weighted or order-weighted coverage.
- Translation availability does not establish linguistic accuracy.
- Other cross-collection relationships remain unverified.
- Final treatment decisions will be documented during Milestone 5H.2.

**Final Validation Status: Completed with documented missing categories and translation gaps**

**Milestone 5H.1: Completed**

### 9.4 Product Category Translation Treatment Decisions

#### 9.4.1 Approved Treatment Strategy

A non-destructive analytical treatment strategy has been adopted to preserve original product categories while supporting consistent category-level business analysis.

| Translation Status | Products | Treatment Decision |
|---|---:|---|
| Translation Available | 32,328 | Use existing English category translations |
| Missing Category | 610 | Assign Unknown Category as a derived analytical label |
| Translation Unavailable | 13 | Retain original Portuguese category names |
| Multiple Translations | 0 | No corrective action required |

#### 9.4.2 Analytical Guidelines

- Preserve all original product documents and category values.
- Generate analytical category labels dynamically through aggregation pipelines.
- Include missing categories as a separate analytical group.
- Retain untranslated categories as distinct categories.
- Do not exclude products solely because category translations are unavailable.
- Do not introduce unverified translations into the original translation collection.
- Apply consistent category labels across business analysis and dashboard visualizations.

### 9.5 Consolidated Product Category Translation Assessment

#### 9.5.1 Consolidated Quality Indicators

| Metric | Result |
|---|---:|
| Total products assessed | 32,951 |
| Products with populated categories | 32,341 |
| Products with available translations | 32,328 |
| Products with missing categories | 610 |
| Products with unavailable translations | 13 |
| Distinct populated categories | 73 |
| Translated categories | 71 |
| Untranslated categories | 2 |
| Multiple translation matches | 0 |
| Overall product translation coverage | 98.11% |
| Category-level translation coverage | 97.26% |
| Translation coverage among categorized products | 99.96% |
| Product documents modified | 0 |
| Product documents deleted | 0 |
| Product documents preserved | 32,951 |
| Product document preservation rate | 100% |

#### 9.5.2 Business Implications

The available category translations provide a foundation for English-language category analysis under BP01, BP03 and BP05.

The approved analytical treatment strategy ensures that missing categories and unavailable translations do not independently cause products to be excluded from business analysis.

#### 9.5.3 Validation Limitations

- Translation availability does not establish linguistic accuracy.
- Product-level coverage does not represent sales-weighted or order-weighted coverage.
- Other cross-collection relationships remain unverified.
- Final analytical coverage depends on successful collection joins and business-specific eligibility filters.

#### 9.5.4 Milestone Completion

Product category translation coverage validation has been completed using an optimized MongoDB aggregation pipeline.

All identified missing categories and translation gaps have been documented, and non-destructive treatment decisions have been approved.

**Final Validation Status: Completed with documented missing categories and translation gaps**

**Milestone 5H — Product Category Translation Coverage: Completed**

**Next Milestone: 5I — Financial Reconciliation**

## 10. Financial Reconciliation

### 10.1 Validation Objectives

- Calculate total merchandise and freight values.
- Calculate total customer payment values.
- Assess aggregate-level financial consistency.
- Identify and document monetary discrepancies.
- Establish reliable financial metrics for business analysis.

### 10.2 Validation Methodology

An optimized aggregate-level reconciliation approach has been adopted to avoid expensive cross-collection lookup operations.

Financial totals are calculated independently from the order_items and order_payments collections using read-only MongoDB aggregation pipelines.

All monetary values are expressed in Brazilian Reais (BRL). Decimal128 data types are used to preserve monetary precision.

### 10.3 Financial Validation Findings

#### 10.3.1 Order Items Collection — Merchandise and Freight Value Assessment

**Validation Details**

- Collection: `order_items`
- Fields Assessed: `price`, `freight_value`
- Expected Document Count: 112,650
- Validated Document Count: 112,650
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Monetary Data Type: Decimal128
- Currency: BRL

**Aggregation Pipeline:** [order-items-financial-summary.json](../validation/financial-reconciliation/order-items-financial-summary.json)

**Aggregation Results:** [order-items-financial-summary-results.json](../validation/financial-reconciliation/order-items-financial-summary-results.json)

**Validation Results**

| Metric | Result |
|---|---:|
| Total item records | 112,650 |
| Total merchandise value (BRL) | 13,591,643.70 |
| Total freight value (BRL) | 2,251,909.54 |
| Total combined value (BRL) | 15,843,553.24 |
| Merchandise contribution | 85.79% |
| Freight contribution | 14.21% |
| Average combined value per item (BRL) | 140.64 |
| Arithmetic discrepancy (BRL) | 0.00 |

**Data Quality Observations**

- All 112,650 item records were accounted for.
- Merchandise and freight totals reconcile exactly with the combined value.
- Monetary precision has been preserved using Decimal128.
- No source documents were modified or deleted.

**Business Implications**

- Merchandise represents 85.79% of the combined value.
- Freight represents 14.21% of the combined value.
- The calculated totals establish a financial baseline for BP01 and BP05.
- The combined value will be compared against customer payment totals during financial reconciliation.

**Validation Limitations**

- Financial totals include all item records regardless of order status.
- Merchandise value does not represent realized corporate revenue or profit.
- Average combined value per item does not represent average order value.
- Individual order-level financial consistency remains unverified.
- Customer payment reconciliation is pending.

**Final Validation Status: Merchandise and freight value assessment completed successfully**

**Milestone 5I.1: Completed**

#### 10.3.2 Order Payments Collection — Customer Payment Value Assessment

**Validation Details**

- Collection: `order_payments`
- Field Assessed: `payment_value`
- Expected Document Count: 103,886
- Validated Document Count: 103,886
- Validation Coverage: 100%
- Execution Tool: MongoDB Compass
- Monetary Data Type: Decimal128
- Currency: BRL

**Aggregation Pipeline:** [order-payments-financial-summary.json](../validation/financial-reconciliation/order-payments-financial-summary.json)

**Aggregation Results:** [order-payments-financial-summary-results.json](../validation/financial-reconciliation/order-payments-financial-summary-results.json)

**Validation Results**

| Metric | Result |
|---|---:|
| Total payment records | 103,886 |
| Total payment value (BRL) | 16,008,872.12 |
| Average payment value (BRL) | 154.10 |
| Zero-value payment records | 9 |
| Non-zero payment records | 103,877 |
| Zero-value payment percentage | 0.0087% |

**Data Quality Observations**

- All 103,886 payment records were accounted for.
- Monetary precision was preserved using Decimal128.
- Nine zero-value payment records were identified, consistent with the previous numerical range validation.
- No source documents were modified or deleted.

**Preliminary Financial Comparison**

| Financial Indicator | Value (BRL) |
|---|---:|
| Total merchandise value | 13,591,643.70 |
| Total freight value | 2,251,909.54 |
| Total combined merchandise and freight value | 15,843,553.24 |
| Total customer payment value | 16,008,872.12 |
| Preliminary financial discrepancy | 165,318.88 |
| Relative discrepancy against combined value | 1.04% |

**Business Implications**

- The calculated payment totals establish a financial baseline for business analysis.
- Customer payment values exceed the combined merchandise and freight value.
- The identified discrepancy requires documentation and appropriate analytical treatment.

**Validation Limitations**

- Payment records do not represent distinct orders.
- Average payment value does not represent average order value.
- Payment totals include all records regardless of associated order status.
- Individual order-level financial consistency remains unverified.
- The underlying cause of the aggregate financial discrepancy has not been established.

**Final Validation Status: Customer payment value assessment completed with documented zero-value payment records**

**Milestone 5I.2: Completed**

**Next Milestone: 5I.3 — Financial Reconciliation and Treatment Decisions**

### 10.4 Aggregate Financial Reconciliation

#### 10.4.1 Reconciliation Methodology

Financial reconciliation was performed by independently aggregating merchandise prices, freight charges and customer payment values.

Financial Discrepancy = Total Customer Payments − (Total Merchandise Value + Total Freight Value)

Relative Discrepancy = (Financial Discrepancy / Combined Merchandise and Freight Value) × 100

#### 10.4.2 Reconciliation Results

| Financial Indicator | Value (BRL) |
|---|---:|
| Total merchandise value | 13,591,643.70 |
| Total freight value | 2,251,909.54 |
| Total combined value | 15,843,553.24 |
| Total customer payment value | 16,008,872.12 |
| Financial discrepancy | 165,318.88 |
| Relative discrepancy | 1.04% |

#### 10.4.3 Reconciliation Findings

- Customer payments exceed the combined merchandise and freight value by BRL 165,318.88.
- The relative discrepancy is approximately 1.04% of the combined merchandise and freight value.
- The underlying cause of the discrepancy has not been established.
- Exact aggregate financial reconciliation has not been achieved.
- Individual order-level reconciliation remains deferred.

### 10.5 Financial Treatment Decisions

A non-destructive, metric-specific financial treatment strategy has been adopted.

| Financial Component | Treatment Decision |
|---|---|
| Merchandise value | Use price for merchandise sales analysis |
| Freight value | Analyse independently from merchandise sales |
| Customer payments | Use payment_value for payment analysis |
| Zero-value payment records | Retain all nine records |
| Financial discrepancy | Document without arbitrary adjustment |
| Order-level reconciliation | Defer due to execution and timeline constraints |
| Original source documents | Preserve without modification |

Financial metrics must use appropriate order-status eligibility criteria during business analysis. Merchandise and payment values must not be treated as interchangeable metrics.

### 10.6 Consolidated Financial Assessment

| Metric | Result |
|---|---:|
| Collections assessed | 2 |
| Item records assessed | 112,650 |
| Payment records assessed | 103,886 |
| Total documents assessed | 216,536 |
| Document assessment coverage | 100% |
| Zero-value payment records | 9 |
| Aggregate financial discrepancy (BRL) | 165,318.88 |
| Relative discrepancy | 1.04% |
| Source documents modified | 0 |
| Source documents deleted | 0 |
| Assessed documents preserved | 216,536 |

#### 10.6.1 Business Implications

- Merchandise sales and customer payment values must be reported separately.
- Freight represents an important component of total transaction value.
- Financial metrics support BP01 and BP05.
- The documented discrepancy must be acknowledged when interpreting financial findings.

#### 10.6.2 Validation Limitations

- Reconciliation was performed at the aggregate level.
- Individual order-level discrepancies and unmatched financial records remain unverified.
- Aggregate differences may conceal offsetting order-level discrepancies.
- Financial totals include records regardless of order status.
- No causal explanation for the financial discrepancy has been established.
- Merchandise and payment values do not represent corporate profit.

**Final Validation Status: Aggregate financial assessment completed with an unresolved monetary discrepancy**

**Milestone 5I — Financial Reconciliation: Completed within revised scope**

**Next Milestone: 5J — Final Data Quality Assessment and Documentation**

## 11. Final Data Quality Assessment

### 11.1 Assessment Overview

The Olist e-commerce dataset has undergone comprehensive collection-level validation and selected cross-collection assessments using MongoDB Compass.

All eight collections and 550,759 original source documents have been preserved.

### 11.2 Consolidated Data Quality Indicators

| Data Quality Indicator | Result |
|---|---:|
| Collections assessed | 8 |
| Source documents assessed | 550,759 |
| Source fields documented | 47 |
| Unexpected source field BSON types | 0 |
| Missing field occurrences | 153,259 |
| Optional blank string occurrences | 29 |
| Explicit null values | 0 |
| Duplicate validated business keys | 0 |
| Exact duplicate source records | 0 |
| Numerical and categorical anomaly occurrences | 18 |
| Missing timestamp occurrences | 4,908 |
| Timestamp anomaly occurrences | 1,400 |
| Products with available translations | 32,328 |
| Products with missing categories | 610 |
| Products with unavailable translations | 13 |
| Overall product translation coverage | 98.11% |
| Category-level translation coverage | 97.26% |
| Aggregate financial discrepancy (BRL) | 165,318.88 |
| Relative financial discrepancy | 1.04% |
| Source documents modified | 0 |
| Source documents deleted | 0 |
| Source documents preserved | 550,759 |
| Source document preservation rate | 100% |

Missing timestamp and product category occurrences are included in the overall missing field count. Anomaly occurrences may overlap and must not be interpreted as distinct affected documents.

### 11.3 Consolidated Data Treatment Decisions

| Data Quality Issue | Approved Treatment |
|---|---|
| Missing optional review comments | Preserve without imputation |
| Missing product categories | Use Unknown Category as a derived label |
| Missing numerical attributes | Exclude only from metrics requiring those attributes |
| Repeated review identifiers | Preserve records using the validated composite business key |
| Zero product weights | Exclude from metrics requiring positive weights |
| Zero payment installments | Exclude from metrics requiring positive installments |
| Zero-value payments | Retain and document |
| Undefined payment types | Retain as a separate category |
| Missing timestamps | Exclude from metrics requiring the missing timestamps |
| Timestamp chronology violations | Exclude from affected duration calculations |
| Out-of-range shipping deadlines | Provisionally exclude from shipping deadline analysis |
| Untranslated product categories | Retain original Portuguese category names |
| Financial discrepancy | Document without arbitrary adjustment |
| Unverified collection relationships | Assess join coverage during relevant business analysis |

All treatment decisions follow a non-destructive, metric-specific approach.

### 11.4 Outstanding Limitations

- Comprehensive cross-collection relationship validation remains deferred.
- Individual order-level financial reconciliation remains deferred.
- The aggregate financial discrepancy of BRL 165,318.88 remains unresolved.
- Translation availability does not establish linguistic accuracy.
- The historical dataset does not necessarily represent current marketplace conditions.
- Observed statistical associations must not be interpreted as causal relationships.

### 11.5 Business Analysis Readiness

| Business Problem | Readiness Status |
|---|---|
| BP01 — Sales and Product Performance | Conditionally ready |
| BP02 — Delivery and Operational Efficiency | Conditionally ready |
| BP03 — Customer Satisfaction and Reviews | Conditionally ready |
| BP04 — Customer Purchasing and Retention Behaviour | Conditionally ready |
| BP05 — Integrated Marketplace Performance | Conditionally ready |

Business analysis must apply appropriate eligibility filters, assess join coverage, prevent duplicate counting and clearly define metric denominators.

### 11.6 Final Dataset Approval

The dataset is conditionally approved for business analysis within the revised validation scope.

The original source data remains unchanged. Identified data quality issues will be addressed dynamically through analytical aggregation pipelines.

This approval does not imply that all data quality issues have been resolved or that all collection relationships have been validated.

**Final Data Quality Status: Conditionally approved for business analysis with documented limitations**

**Milestone 5J: Completed**

**Phase 5 — Data Cleaning and Validation: Completed within revised scope**

**Next Phase: Phase 6 — Business Problem Analysis**
