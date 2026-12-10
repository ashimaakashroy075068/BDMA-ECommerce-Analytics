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
| products | 32,951 | 32,951 | Completed |
| sellers | 3,095 | 3,095 | Completed |
| order_payments | 103,886 | 103,886 | Completed |
| order_reviews | 99,224 | 99,224 | Completed |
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

## 6. Import Log — Products Collection

### 6.1 Import Details

- Source File: `olist_products_dataset.csv`
- Target Database: `olist_ecommerce`
- Target Collection: `products`
- Import Method: MongoDB Compass CSV Import
- Import Date: 10 December 2026
- Expected Document Count: 32,951
- Actual Document Count: 32,951
- Difference in Document Count: 0
- Import Completeness by Count: 100%
- Import Status: Successful

### 6.2 Field Data Type Configuration

| Field Name | Recommended BSON Data Type |
|---|---|
| product_id | String |
| product_category_name | String |
| product_name_lenght | Int32 |
| product_description_lenght | Int32 |
| product_photos_qty | Int32 |
| product_weight_g | Int32 |
| product_length_cm | Int32 |
| product_height_cm | Int32 |
| product_width_cm | Int32 |

Double is an acceptable alternative for numerical fields where the original CSV representation prevents direct Int32 import. The exact configured numerical types will be confirmed during data type validation.

MongoDB automatically generates an `_id` field for each imported document when one is not provided.

The original field names `product_name_lenght` and `product_description_lenght` have been preserved despite spelling inconsistencies in the source dataset.

### 6.3 Import Procedure

1. Connected MongoDB Compass to the MongoDB Atlas cluster.
2. Selected the `olist_ecommerce` database.
3. Created the `products` collection.
4. Selected the CSV import option.
5. Selected `olist_products_dataset.csv`.
6. Configured appropriate data types for all nine source fields.
7. Executed the import operation.
8. Verified the imported document count against the expected count.
9. Inspected sample documents and missing values.

### 6.4 Initial Validation Results

| Validation Check | Result |
|---|---|
| Collection created successfully | Passed |
| CSV import completed | Passed |
| Expected document count matched | Passed |
| Source field data types configured | Completed |
| Original field names preserved | Passed |
| Sample documents inspected | Completed |
| Preliminary missing value inspection | Completed |
| Comprehensive BSON data type validation | Pending |
| Duplicate product ID validation | Pending |
| Missing value quantification | Pending |
| Product weight and dimension validation | Pending |
| Product category validation | Pending |
| Collection relationship validation | Pending |

### 6.5 Collection Relationships

The `products` collection establishes logical relationships with the following collections:

| Related Collection | Linking Field | Expected Relationship |
|---|---|---|
| order_items | product_id | One-to-many |
| product_category_translation | product_category_name | Many-to-one for matched categories |

A single product may appear in multiple order item records.

The `product_id` field represents the expected unique business identifier for each product.

The `product_category_name` field will be used to associate Portuguese product category names with their corresponding English translations.

These relationships will be formally verified during the data validation phase.

### 6.6 Analytical Considerations

- Product categories will be used to analyse merchandise sales across different product segments.
- Product categories will also support category-wise customer satisfaction analysis.
- Product weight and dimensions may support exploratory analysis of logistics performance.
- Missing product categories, weights and dimensions will not be arbitrarily replaced.
- Missing numerical values must not be automatically interpreted as zero.
- Original source field names will be preserved unless transformations are explicitly documented.
- Category translations will be obtained from the product category translation collection.

### 6.7 Observations

The products dataset was successfully imported into MongoDB Atlas using MongoDB Compass.

The actual document count matches the expected dataset count of 32,951.

The collection provides product-level attributes required for category-wise sales analysis, customer satisfaction analysis and potential logistics-related investigations.

The collection will primarily support BP01 — Sales and Product Performance, BP03 — Customer Satisfaction and Reviews, and BP05 — Integrated Marketplace Performance.

Detailed data-quality and relationship validation will be performed during the data cleaning and validation phase.

## 7. Import Log — Sellers Collection

### 7.1 Import Details

- Source File: `olist_sellers_dataset.csv`
- Target Database: `olist_ecommerce`
- Target Collection: `sellers`
- Import Method: MongoDB Compass CSV Import
- Import Date: 10 December 2026
- Expected Document Count: 3,095
- Actual Document Count: 3,095
- Difference in Document Count: 0
- Import Completeness by Count: 100%
- Import Status: Successful

### 7.2 Field Data Type Configuration

| Field Name | Configured BSON Data Type |
|---|---|
| seller_id | String |
| seller_zip_code_prefix | String |
| seller_city | String |
| seller_state | String |

MongoDB automatically generates an `_id` field for each imported document when one is not provided.

The `seller_zip_code_prefix` field has been configured as String because it represents a geographical identifier rather than a numerical measurement. This is consistent with the data type configuration of `customer_zip_code_prefix` in the customers collection.

### 7.3 Import Procedure

1. Connected MongoDB Compass to the MongoDB Atlas cluster.
2. Selected the `olist_ecommerce` database.
3. Created the `sellers` collection.
4. Selected the CSV import option.
5. Selected `olist_sellers_dataset.csv`.
6. Configured all four source fields as String.
7. Executed the import operation.
8. Verified the imported document count against the expected count.
9. Inspected sample documents and seller geographical attributes.

### 7.4 Initial Validation Results

| Validation Check | Result |
|---|---|
| Collection created successfully | Passed |
| CSV import completed | Passed |
| Expected document count matched | Passed |
| All four source fields configured as String | Completed |
| Original field names preserved | Passed |
| Sample documents inspected | Completed |
| Preliminary geographical data inspection | Completed |
| Comprehensive BSON data type validation | Pending |
| Duplicate seller ID validation | Pending |
| Missing value assessment | Pending |
| Seller city and state consistency validation | Pending |
| Seller postal code validation | Pending |
| Relationship with order_items collection | Pending validation |

### 7.5 Collection Relationships

The `sellers` collection establishes a logical relationship with the `order_items` collection through the common `seller_id` field.

| Related Collection | Linking Field | Expected Relationship |
|---|---|---|
| order_items | seller_id | One-to-many |

A single seller may fulfil multiple order items. Therefore, the `seller_id` field is expected to be unique within the sellers collection but may appear multiple times within the order_items collection.

The sellers collection can also be indirectly associated with the orders and customers collections through the order_items collection.

These relationships and uniqueness assumptions will be formally verified during the data validation phase.

### 7.6 Analytical Considerations

- Seller geographical information will support state-wise and city-wise marketplace analysis.
- Seller-level merchandise sales can be calculated by combining sellers and order_items.
- Seller-level delivery performance can be investigated by combining sellers, order_items and orders.
- Customer and seller state information can support comparisons between interstate and intrastate deliveries.
- A single order may contain items from multiple sellers.
- Duplicate order counts must be avoided when calculating seller-level delivery metrics.
- Order-level delivery delays cannot automatically be attributed to an individual seller.
- Geographical inconsistencies and missing values will be addressed during the data validation phase.

### 7.7 Observations

The sellers dataset was successfully imported into MongoDB Atlas using MongoDB Compass.

The actual document count matches the expected dataset count of 3,095.

All four source fields were successfully configured as String.

The collection provides seller-level identification and geographical information required for marketplace sales analysis and delivery performance investigations.

The collection will primarily support BP02 — Delivery and Operational Efficiency, while also contributing to BP01 — Sales and Product Performance and BP05 — Integrated Marketplace Performance.

Detailed data-quality and relationship validation will be performed during the data cleaning and validation phase.

## 8. Import Log — Order Payments Collection

### 8.1 Import Details

- Source File: `olist_order_payments_dataset.csv`
- Target Database: `olist_ecommerce`
- Target Collection: `order_payments`
- Import Method: MongoDB Compass CSV Import
- Import Date: 10 December 2026
- Expected Document Count: 103,886
- Actual Document Count: 103,886
- Difference in Document Count: 0
- Import Completeness by Count: 100%
- Import Status: Successful

### 8.2 Field Data Type Configuration

| Field Name | Configured BSON Data Type |
|---|---|
| order_id | String |
| payment_sequential | Int32 |
| payment_type | String |
| payment_installments | Int32 |
| payment_value | Decimal128 |

MongoDB automatically generates an `_id` field for each imported document when one is not provided.

The `payment_value` field has been configured as Decimal128 to preserve monetary precision and maintain consistency with the `price` and `freight_value` fields in the order_items collection.

The `payment_sequential` and `payment_installments` fields have been configured as Int32 because they represent whole-number values.

### 8.3 Import Procedure

1. Connected MongoDB Compass to the MongoDB Atlas cluster.
2. Selected the `olist_ecommerce` database.
3. Created the `order_payments` collection.
4. Selected the CSV import option.
5. Selected `olist_order_payments_dataset.csv`.
6. Configured the appropriate BSON data types for all five source fields.
7. Executed the import operation.
8. Verified the imported document count against the expected count.
9. Inspected sample documents and payment method values.

### 8.4 Initial Validation Results

| Validation Check | Result |
|---|---|
| Collection created successfully | Passed |
| CSV import completed | Passed |
| Expected document count matched | Passed |
| Source field data types configured | Completed |
| payment_value configured as Decimal128 | Completed |
| Integer fields configured as Int32 | Completed |
| Sample documents inspected | Completed |
| Preliminary payment method inspection | Completed |
| Comprehensive BSON data type validation | Pending |
| Duplicate payment record validation | Pending |
| Missing value assessment | Pending |
| Payment method validation | Pending |
| Payment instalment validation | Pending |
| Payment value validation | Pending |
| Relationship with orders collection | Pending validation |
| Payment and merchandise value reconciliation | Pending |

### 8.5 Collection Relationships

The `order_payments` collection establishes a logical relationship with the `orders` collection through the common `order_id` field.

| Related Collection | Linking Field | Expected Relationship |
|---|---|---|
| orders | order_id | Many-to-one |

A single order may contain multiple payment records because customers may use more than one payment method to complete a purchase.

Therefore, the `order_id` field is not expected to be unique within the order_payments collection.

The combination of `order_id` and `payment_sequential` represents the expected unique business key for each payment record.

The order_payments collection can also be associated with the order_items collection through the common order_id field for financial reconciliation.

These relationships and uniqueness assumptions will be formally verified during the data validation phase.

### 8.6 Analytical Considerations

- The `payment_value` field represents recorded payment amounts in Brazilian Real (BRL).
- Payment values must be distinguished from merchandise sales and freight charges.
- Payment records must not be interpreted as unique orders.
- The `payment_installments` field represents the number of instalments rather than the number of separate payment records.
- Payment method preferences can be analysed using the `payment_type` field.
- Merchandise and freight values can be compared with recorded payment values at the order level.
- Item and payment records must be aggregated appropriately before financial reconciliation to avoid duplicate monetary totals.
- Undefined payment methods, unusual instalment values and invalid payment amounts will be investigated during data validation.
- Recorded payment values must not automatically be interpreted as Olist's corporate revenue or profit.

### 8.7 Observations

The order payments dataset was successfully imported into MongoDB Atlas using MongoDB Compass.

The actual document count matches the expected dataset count of 103,886.

Decimal128 was successfully configured for the payment_value field, ensuring consistency with the monetary data type configuration of the order_items collection.

The payment_sequential and payment_installments fields were successfully configured as Int32.

The collection provides payment-related information that can support transaction value analysis, payment method analysis, customer purchasing behaviour analysis and financial reconciliation.

The collection will primarily support supplementary investigations under BP01 — Sales and Product Performance and BP05 — Integrated Marketplace Performance.

Detailed data-quality and relationship validation will be performed during the data cleaning and validation phase.

## 9. Import Log — Order Reviews Collection

### 9.1 Import Details

- Source File: `olist_order_reviews_dataset.csv`
- Target Database: `olist_ecommerce`
- Target Collection: `order_reviews`
- Import Method: MongoDB Compass CSV Import
- Expected Document Count: 99,224
- Actual Document Count: 99,224
- Difference in Document Count: 0
- Import Completeness by Count: 100%
- Import Status: Successful
- Import Errors: None reported
- Import Warnings: None reported

### 9.2 Field Data Type Configuration

| Field Name | Configured BSON Data Type |
|---|---|
| review_id | String |
| order_id | String |
| review_score | Int32 |
| review_comment_title | String |
| review_comment_message | String |
| review_creation_date | Date |
| review_answer_timestamp | Date |

MongoDB automatically generates an `_id` field for each imported document when one is not provided.

The `review_score` field has been configured as Int32 because customer ratings are represented by whole-number values ranging from 1 to 5.

The `review_creation_date` and `review_answer_timestamp` fields have been configured as Date to facilitate chronological analysis and review response-time calculations.

Missing review titles and comments have been preserved without arbitrary replacement or deletion of the associated review records.

### 9.3 Import Procedure

1. Connected MongoDB Compass to the MongoDB Atlas cluster.
2. Selected the `olist_ecommerce` database.
3. Created the `order_reviews` collection.
4. Selected the CSV import option.
5. Selected `olist_order_reviews_dataset.csv`.
6. Configured the appropriate BSON data types for all seven source fields.
7. Executed the import operation.
8. Verified the imported document count against the expected count.
9. Inspected sample documents and review score values.
10. Confirmed that MongoDB Compass did not display any import errors or warnings.

### 9.4 Initial Validation Results

| Validation Check | Result |
|---|---|
| Collection created successfully | Passed |
| CSV import completed | Passed |
| Expected document count matched | Passed |
| Source field data types configured | Completed |
| review_score configured as Int32 | Completed |
| Review timestamp fields configured as Date | Completed |
| Original field names preserved | Passed |
| Sample documents inspected | Completed |
| Missing review comments preserved | Completed |
| Preliminary review score inspection | Completed |
| Import errors and warnings | None reported |
| Comprehensive BSON data type validation | Pending |
| Duplicate review record assessment | Pending |
| Missing value quantification | Pending |
| Review score range validation | Pending |
| Review timestamp consistency validation | Pending |
| Multiple reviews per order assessment | Pending |
| Relationship with orders collection | Pending validation |

### 9.5 Collection Relationships

The `order_reviews` collection establishes a logical relationship with the `orders` collection through the common `order_id` field.

| Related Collection | Linking Field | Expected Relationship |
|---|---|---|
| orders | order_id | Many-to-one |

An order may have no associated review, one review or multiple review records.

Therefore, the `order_id` field must not automatically be treated as unique within the order_reviews collection. The uniqueness of `review_id` must also be formally assessed before duplicate records are identified or removed.

The order_reviews collection can be indirectly associated with the customers, order_items and products collections through the orders collection.

These relationships and cardinality assumptions will be formally verified during the data validation phase.

### 9.6 Customer Satisfaction Classification

For the purpose of BP03 — Customer Satisfaction and Reviews, the following analytical classification will be adopted:

| Review Score | Satisfaction Level | Review Category |
|---|---|---|
| 5 | Very satisfied | Positive |
| 4 | Satisfied | Positive |
| 3 | Neutral | Neutral |
| 2 | Dissatisfied | Negative |
| 1 | Very dissatisfied | Negative |

This classification is an analytical convention adopted for the project and is not an additional field provided in the original dataset.

### 9.7 Analytical Considerations

- Review scores will be used to measure customer satisfaction.
- Average review scores will be calculated using valid ratings.
- Positive reviews will include ratings of 4 and 5.
- Negative reviews will include ratings of 1 and 2.
- Reviews with a rating of 3 will be classified as neutral.
- Missing review comments do not necessarily indicate invalid reviews.
- Original Portuguese review text will be preserved.
- Review coverage will be calculated using distinct reviewed orders rather than the total number of review documents.
- Multiple reviews associated with the same order must be handled consistently during order-level analysis.
- Delivery performance and customer satisfaction can be investigated by combining order_reviews and orders.
- Customer satisfaction across geographical regions can be investigated by combining order_reviews, orders and customers.
- Product category satisfaction can be investigated by combining order_reviews, order_items and products.
- Order-level review scores must not automatically be interpreted as individual product ratings.
- Associations between delivery delays and customer satisfaction must not be interpreted as proof of causation.

### 9.8 Observations

The order reviews dataset was successfully imported into MongoDB Atlas using MongoDB Compass.

The actual document count matches the expected dataset count of 99,224.

The review_score field was successfully configured as Int32, while review_creation_date and review_answer_timestamp were successfully configured as Date.

MongoDB Compass did not display any import errors or warnings.

Missing review titles and messages have been preserved to avoid unnecessary loss of valid numerical ratings.

The collection provides customer feedback and satisfaction information required for review distribution analysis, geographical satisfaction analysis and delivery performance investigations.

The collection will primarily support BP03 — Customer Satisfaction and Reviews, while also contributing to BP02 — Delivery and Operational Efficiency and BP05 — Integrated Marketplace Performance.

Detailed data-quality and relationship validation will be performed during the data cleaning and validation phase.

## 10. Import Status

- [x] Orders
- [x] Customers
- [x] Order Items
- [x] Products
- [x] Sellers
- [x] Order Payments
- [x] Order Reviews
- [ ] Product Category Translation

This document will be updated after each successful collection import.
