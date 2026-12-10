# Data Import Log

## 1. Overview

This document maintains a record of the dataset import activities performed during the BDMA E-Commerce Analytics project.

**Database:** `olist_ecommerce`

**Database Platform:** MongoDB Atlas

**Import Tool:** MongoDB Compass

**Source:** Olist Brazilian E-Commerce Public Dataset

**Source URL:** https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

**Source File Format:** CSV

## 2. Collection Import Summary

| Collection | Expected Documents | Imported Documents | Status |
|---|---:|---:|---|
| orders | 99,441 | 99,441 | Completed |
| customers | 99,441 | 99,441 | Completed |
| order_items | 112,650 | 112,650 | Completed |
| products | Pending verification | — | Pending |
| sellers | Pending verification | — | Pending |
| order_payments | Pending verification | — | Pending |
| order_reviews | Pending verification | — | Pending |
| product_category_translation | Pending verification | — | Pending |

## 3. Import Log — Orders Collection

### 3.1 Import Details

- Source File: `olist_orders_dataset.csv`
- Target Database: `olist_ecommerce`
- Target Collection: `orders`
- Import Method: MongoDB Compass CSV Import
- Import Date: 10 December 2026
- Expected Document Count: 99,441
- Actual Document Count: 99,441
- Difference in Document Count: 0
- Import Completeness by Count: 100%
- Import Status: Successful

### 3.2 Field Data Type Configuration

| Field Name | Configured BSON Data Type |
|---|---|
| order_id | String |
| customer_id | String |
| order_status | String |
| order_purchase_timestamp | Date |
| order_approved_at | Date |
| order_delivered_carrier_date | Date |
| order_delivered_customer_date | Date |
| order_estimated_delivery_date | Date |

MongoDB automatically generates an `_id` field for each imported document when one is not provided.

### 3.3 Import Procedure

1. Connected MongoDB Compass to the MongoDB Atlas cluster.
2. Selected the `olist_ecommerce` database.
3. Opened the `orders` collection.
4. Selected the CSV import option.
5. Selected `olist_orders_dataset.csv`.
6. Configured the appropriate data types for all eight source fields.
7. Executed the import operation.
8. Verified the imported document count against the expected count.

### 3.4 Initial Validation Results

| Validation Check | Result |
|---|---|
| CSV import completed | Passed |
| Expected document count matched | Passed |
| Source field data types configured | Completed |
| Stored BSON data type validation | Pending detailed validation |
| Duplicate order ID validation | Pending |
| Missing value assessment | Pending |
| Order status validation | Pending |
| Timestamp consistency validation | Pending |

### 3.5 Observations

The orders dataset was successfully imported into MongoDB Atlas using MongoDB Compass.

The imported document count matches the expected dataset count.

Timestamp fields were configured as BSON Date values to support time-based analysis, delivery duration calculations and delivery performance comparisons.

Detailed data-quality checks will be performed during the data validation and cleaning phase.

## 4. Import Log — Customers Collection

### 4.1 Import Details

- Source File: `olist_customers_dataset.csv`
- Target Database: `olist_ecommerce`
- Target Collection: `customers`
- Import Method: MongoDB Compass CSV Import
- Import Date: 10 December 2026
- Expected Document Count: 99,441
- Actual Document Count: 99,441
- Difference in Document Count: 0
- Import Completeness by Count: 100%
- Import Status: Successful

### 4.2 Field Data Type Configuration

| Field Name | Configured BSON Data Type |
|---|---|
| customer_id | String |
| customer_unique_id | String |
| customer_zip_code_prefix | String |
| customer_city | String |
| customer_state | String |

MongoDB automatically generates an `_id` field for each imported document when one is not provided.

The `customer_zip_code_prefix` field has been configured as a String because it represents a geographical identifier rather than a numerical measurement.

### 4.3 Import Procedure

1. Connected MongoDB Compass to the MongoDB Atlas cluster.
2. Selected the `olist_ecommerce` database.
3. Created the `customers` collection.
4. Selected the CSV import option.
5. Selected `olist_customers_dataset.csv`.
6. Configured all five source fields as String.
7. Executed the import operation.
8. Verified the imported document count against the expected count.
9. Inspected sample documents.

### 4.4 Initial Validation Results

| Validation Check | Result |
|---|---|
| Collection created successfully | Passed |
| CSV import completed | Passed |
| Expected document count matched | Passed |
| Source field data types configured | Completed |
| Sample documents inspected | Completed |
| Comprehensive BSON data type validation | Pending |
| Duplicate customer ID validation | Pending |
| Missing value assessment | Pending |
| Customer geographical data validation | Pending |
| Relationship with orders collection | Pending validation |

### 4.5 Collection Relationship

The `customers` collection is logically related to the `orders` collection through the common `customer_id` field.

The `customer_unique_id` field identifies individual customers across multiple order records and will be used to analyse repeat purchasing behaviour.

The relationship between the two collections will be verified during the data validation phase.

### 4.6 Observations

The customers dataset was successfully imported into MongoDB Atlas using MongoDB Compass.

The actual document count matches the expected dataset count.

The customers collection will support geographical sales analysis, delivery performance analysis, customer satisfaction analysis and customer retention analysis.

Detailed data-quality and relationship validation will be performed during the data cleaning and validation phase.

## 5. Import Log — Order Items Collection

### 5.1 Import Details

- Source File: `olist_order_items_dataset.csv`
- Target Database: `olist_ecommerce`
- Target Collection: `order_items`
- Import Method: MongoDB Compass CSV Import
- Import Date: 10 December 2026
- Expected Document Count: 112,650
- Actual Document Count: 112,650
- Difference in Document Count: 0
- Import Completeness by Count: 100%
- Import Status: Successful

### 5.2 Field Data Type Configuration

| Field Name | Configured BSON Data Type |
|---|---|
| order_id | String |
| order_item_id | Int32 |
| product_id | String |
| seller_id | String |
| shipping_limit_date | Date |
| price | Decimal128 |
| freight_value | Decimal128 |

MongoDB automatically generates an `_id` field for each imported document when one is not provided.

The `price` and `freight_value` fields have been configured as Decimal128 to preserve decimal precision and minimise rounding errors during monetary calculations.

### 5.3 Import Procedure

1. Connected MongoDB Compass to the MongoDB Atlas cluster.
2. Selected the `olist_ecommerce` database.
3. Created the `order_items` collection.
4. Selected the CSV import option.
5. Selected `olist_order_items_dataset.csv`.
6. Configured the appropriate BSON data types for all seven source fields.
7. Executed the import operation.
8. Verified the imported document count against the expected count.
9. Inspected sample documents.

### 5.4 Initial Validation Results

| Validation Check | Result |
|---|---|
| Collection created successfully | Passed |
| CSV import completed | Passed |
| Expected document count matched | Passed |
| Source field data types configured | Completed |
| Monetary fields configured as Decimal128 | Completed |
| Sample documents inspected | Completed |
| Comprehensive BSON data type validation | Pending |
| Duplicate order item validation | Pending |
| Missing value assessment | Pending |
| Price and freight value validation | Pending |
| Shipping deadline validation | Pending |
| Collection relationship validation | Pending |

### 5.5 Collection Relationships

The `order_items` collection establishes logical relationships with the following collections:

| Related Collection | Linking Field | Expected Relationship |
|---|---|---|
| orders | order_id | Many-to-one |
| products | product_id | Many-to-one |
| sellers | seller_id | Many-to-one |

A single order may contain multiple order items. Therefore, the `order_id` field is not expected to be unique within the `order_items` collection.

The combination of `order_id` and `order_item_id` represents the expected unique business key for each order item.

These relationships and uniqueness assumptions will be verified during the data validation phase.

### 5.6 Analytical Considerations

- The `price` field represents merchandise value in Brazilian Real (BRL).
- The `freight_value` field represents freight charges allocated to individual order items.
- Merchandise sales and freight charges will be analysed separately.
- The number of order item documents must not be interpreted as the number of unique orders.
- Order status will be considered when calculating completed sales.
- Merchandise sales value must not be interpreted as Olist's corporate revenue or profit.

### 5.7 Observations

The order items dataset was successfully imported into MongoDB Atlas using MongoDB Compass.

The actual document count matches the expected dataset count of 112,650.

Decimal128 was selected for monetary fields to support precise financial calculations.

The collection will primarily support sales and product performance analysis, seller-level analysis and the integrated marketplace performance investigation.

Detailed data-quality and relationship validation will be performed during the data cleaning and validation phase.

## 6. Import Status

- [x] Orders
- [x] Customers
- [x] Order Items
- [ ] Products
- [ ] Sellers
- [ ] Order Payments
- [ ] Order Reviews
- [ ] Product Category Translation

This document will be updated after each successful collection import.
