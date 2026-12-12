# Data Dictionary

## 1. Overview

This document defines the structure, business meaning, BSON data types, business identifiers and expected validation rules for the MongoDB collections used in the BDMA E-Commerce Analytics project.

**Project Title:** Improving E-commerce Marketplace Performance: A MongoDB-based investigation of sales, delivery operations and customer satisfaction.

**Source Dataset:** Olist Brazilian E-Commerce Public Dataset

**Source URL:** https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

**Database Name:** `olist_ecommerce`

**Database Platform:** MongoDB Atlas

**Database Management Tool:** MongoDB Compass

**Visualisation Tool:** MongoDB Atlas Charts

**Dataset Period:** 2016–2018

**Monetary Currency:** Brazilian Real (BRL)

**Total Collections:** 8

**Total Imported Documents:** 550,759

**Total Original Source Fields:** 47

**Document Version:** 1.0

**Document Status:** Initial data dictionary — pending comprehensive data validation.

## 2. Purpose

The data dictionary establishes a consistent understanding of the dataset across all project team members.

Its primary objectives are to:

- Document the structure and business meaning of all source fields.
- Identify configured and expected BSON data types.
- Define business identifiers and logical collection relationships.
- Establish expected data validation rules.
- Document missing value policies.
- Support reproducible MongoDB aggregation pipelines.
- Maintain consistency across business analyses and dashboards.
- Prevent incorrect interpretation of business metrics.

## 3. Data Dictionary Conventions

### 3.1 BSON Data Types

| BSON Data Type | Description |
|---|---|
| ObjectId | MongoDB document identifier |
| String | Textual information and identifiers |
| Int32 | 32-bit whole-number value |
| Double | Double-precision floating-point numerical value |
| Decimal128 | High-precision decimal numerical value |
| Date | Date and time value stored in BSON date format |

### 3.2 Key Classification

| Classification | Meaning |
|---|---|
| PK | Expected unique primary business key |
| FK | Logical reference to another collection |
| CK | Component of a composite business key |
| BK | Business identifier not necessarily unique within the collection |
| NK | Non-key attribute |

Primary business keys and foreign keys represent logical dataset relationships. MongoDB does not automatically enforce their uniqueness or referential integrity.

### 3.3 Missing Value Policy

| Policy | Meaning |
|---|---|
| No | A populated value is expected |
| Yes | Missing values may be acceptable |
| Conditional | Missing values may be acceptable depending on the business context |

These policies are analytical expectations rather than enforced database schema constraints.

Missing values may appear as null values, absent fields or empty strings. Their actual representation will be assessed during data validation.

### 3.4 MongoDB-Generated Identifier

All eight collections contain a MongoDB-generated `_id` field.

| Field Name | BSON Type | Description | Missing Allowed |
|---|---|---|---|
| _id | ObjectId | Unique MongoDB document identifier | No |

The `_id` field is not part of the original CSV datasets and is excluded from the count of 47 original source fields.

### 3.5 Validation Status

The data types documented below are based on the import configuration and preliminary sample inspections.

Comprehensive stored BSON data type validation remains pending. Numerical field types in the products collection require specific confirmation.

## 4. Orders Collection

**Collection Name:** `orders`

**Source File:** `olist_orders_dataset.csv`

**Document Count:** 99,441

**Source Fields:** 8

**Granularity:** One document is expected to represent one order.

### 4.1 Field Definitions

| Field Name | BSON Type | Description | Key | Missing Allowed | Expected Validation Rule |
|---|---|---|---|---|---|
| order_id | String | Unique identifier assigned to an order | PK | No | Non-empty and unique |
| customer_id | String | Identifier of the order-associated customer record | FK | No | Must reference customers.customer_id |
| order_status | String | Current or final recorded status of the order | NK | No | Must belong to an accepted order status category |
| order_purchase_timestamp | Date | Date and time when the order was placed | NK | No | Valid purchase timestamp |
| order_approved_at | Date | Date and time when the order payment was approved | NK | Conditional | Expected to be on or after purchase timestamp |
| order_delivered_carrier_date | Date | Date and time when the order was handed to the logistics carrier | NK | Conditional | Expected to be on or after purchase and approval when available |
| order_delivered_customer_date | Date | Actual date and time when the customer received the order | NK | Conditional | Expected to be on or after purchase and carrier handover when available |
| order_estimated_delivery_date | Date | Estimated delivery date communicated to the customer | NK | No | Expected to be on or after purchase date |

### 4.2 Expected Order Status Values

| Value | Description |
|---|---|
| delivered | Order delivered to the customer |
| shipped | Order dispatched but not recorded as delivered |
| canceled | Order cancelled |
| unavailable | Order could not be fulfilled due to unavailability |
| invoiced | Order invoiced |
| processing | Order undergoing processing |
| approved | Order approved |
| created | Order created |

The actual distinct status values will be verified during categorical validation.

### 4.3 Business Applications

- Order volume analysis
- Monthly sales trends
- Delivery duration analysis
- Delivery delay assessment
- Order fulfilment analysis
- Customer purchasing behaviour analysis

**Relevant Business Problems:** BP01, BP02, BP03, BP04 and BP05.

## 5. Customers Collection

**Collection Name:** `customers`

**Source File:** `olist_customers_dataset.csv`

**Document Count:** 99,441

**Source Fields:** 5

**Granularity:** One document is expected to represent an order-associated customer record.

### 5.1 Field Definitions

| Field Name | BSON Type | Description | Key | Missing Allowed | Expected Validation Rule |
|---|---|---|---|---|---|
| customer_id | String | Identifier assigned to an order-associated customer record | PK | No | Non-empty and unique |
| customer_unique_id | String | Identifier representing a customer across multiple purchases | BK | No | Non-empty; repeated values are permitted |
| customer_zip_code_prefix | String | First five digits of the customer's postal code | NK | No | Valid postal code prefix; assess leading-zero preservation |
| customer_city | String | City where the customer is located | NK | No | Non-empty geographical name |
| customer_state | String | Brazilian state abbreviation associated with the customer | NK | No | Valid Brazilian state or federal district abbreviation |

### 5.2 Customer Identification Policy

The customer_id field identifies an order-associated customer record.

The customer_unique_id field identifies a customer across multiple orders.

Customer retention, repeat purchase rates and unique customer counts must therefore be calculated using customer_unique_id rather than customer_id.

### 5.3 Business Applications

- Geographical sales analysis
- Customer segmentation
- Customer retention analysis
- Repeat purchase analysis
- Regional customer satisfaction analysis

**Relevant Business Problems:** BP01, BP02, BP03, BP04 and BP05.

## 6. Order Items Collection

**Collection Name:** `order_items`

**Source File:** `olist_order_items_dataset.csv`

**Document Count:** 112,650

**Source Fields:** 7

**Granularity:** One document represents an individual item position within an order.

### 6.1 Field Definitions

| Field Name | BSON Type | Description | Key | Missing Allowed | Expected Validation Rule |
|---|---|---|---|---|---|
| order_id | String | Identifier of the associated order | FK / CK | No | Must reference orders.order_id |
| order_item_id | Int32 | Sequential item position within an order | CK | No | Positive integer |
| product_id | String | Identifier of the purchased product | FK | No | Must reference products.product_id |
| seller_id | String | Identifier of the seller fulfilling the item | FK | No | Must reference sellers.seller_id |
| shipping_limit_date | Date | Deadline for the seller to hand over the item for shipment | NK | No | Valid timestamp; assess consistency with purchase and approval |
| price | Decimal128 | Merchandise price of the individual order item in BRL | NK | No | Expected to be greater than zero |
| freight_value | Decimal128 | Freight charge associated with the order item in BRL | NK | No | Expected to be non-negative |

### 6.2 Composite Business Key

The combination of order_id and order_item_id is expected to uniquely identify an order item.

Repeated order_id values are permitted because one order may contain multiple items.

### 6.3 Monetary Interpretation

The price field represents merchandise value rather than Olist's corporate revenue or profit.

The freight_value field represents freight charges and must be analysed separately from merchandise sales.

### 6.4 Business Applications

- Merchandise sales analysis
- Product category performance
- Seller performance
- Freight charge analysis
- Average order value calculation
- Financial reconciliation

**Relevant Business Problems:** BP01, BP02, BP03 and BP05.

## 7. Products Collection

**Collection Name:** `products`

**Source File:** `olist_products_dataset.csv`

**Document Count:** 32,951

**Source Fields:** 9

**Granularity:** One document is expected to represent one product.

### 7.1 Field Definitions

| Field Name | Expected BSON Type | Description | Key | Missing Allowed | Expected Validation Rule |
|---|---|---|---|---|---|
| product_id | String | Unique identifier assigned to a product | PK | No | Non-empty and unique |
| product_category_name | String | Original Portuguese product category name | FK | Yes | Assess category presence and translation coverage |
| product_name_lenght | Int32 | Number of characters in the product name | NK | Yes | Non-negative whole-number value |
| product_description_lenght | Int32 | Number of characters in the product description | NK | Yes | Non-negative whole-number value |
| product_photos_qty | Int32 | Number of photographs associated with the product | NK | Yes | Non-negative whole-number value |
| product_weight_g | Int32 | Product weight measured in grams | NK | Yes | Non-negative value; investigate zero weights |
| product_length_cm | Int32 | Product length measured in centimetres | NK | Yes | Positive value when present |
| product_height_cm | Int32 | Product height measured in centimetres | NK | Yes | Positive value when present |
| product_width_cm | Int32 | Product width measured in centimetres | NK | Yes | Positive value when present |

### 7.2 Source Field Naming

The original source field names product_name_lenght and product_description_lenght contain spelling inconsistencies.

These field names have been preserved to maintain traceability to the original dataset.

### 7.3 Numerical Data Type Status

Int32 was recommended for whole-number product attributes. Double is an acceptable alternative where source CSV numerical formatting required it.

The actual stored BSON types of these numerical fields will be confirmed during Milestone 5B.

### 7.4 Missing Value Policy

Missing product categories and product attributes must not automatically be replaced with zero or arbitrary values.

Products with missing categories should remain eligible for overall marketplace analysis where their other required attributes are valid.

### 7.5 Business Applications

- Product category sales analysis
- Product category satisfaction analysis
- Product assortment analysis
- Product characteristics and logistics analysis

**BSON Data Type Verification**

Comprehensive BSON data type validation has been completed for the `products` collection under Milestone 5B.4.

All seven numerical source fields have been confirmed as Int32 wherever populated. Both textual source fields contain String values wherever populated.

All 32,951 documents were assessed, with no unexpected BSON data types identified. Missing values were identified in eight source fields.

Refer to the [Data Validation Log](data-validation-log.md) for detailed validation findings.

**Relevant Business Problems:** BP01, BP02, BP03 and BP05.

## 8. Sellers Collection

**Collection Name:** `sellers`

**Source File:** `olist_sellers_dataset.csv`

**Document Count:** 3,095

**Source Fields:** 4

**Granularity:** One document is expected to represent one seller.

### 8.1 Field Definitions

| Field Name | BSON Type | Description | Key | Missing Allowed | Expected Validation Rule |
|---|---|---|---|---|---|
| seller_id | String | Unique identifier assigned to a seller | PK | No | Non-empty and unique |
| seller_zip_code_prefix | String | First five digits of the seller's postal code | NK | No | Valid postal code prefix; assess leading-zero preservation |
| seller_city | String | City where the seller is located | NK | No | Non-empty geographical name |
| seller_state | String | Brazilian state abbreviation associated with the seller | NK | No | Valid Brazilian state or federal district abbreviation |

### 8.2 Business Applications

- Seller geographical distribution
- Seller merchandise sales performance
- Seller-associated delivery performance
- Interstate and intrastate delivery comparisons
- Regional marketplace performance

Order-level delivery delays must not automatically be attributed solely to an individual seller.

**Relevant Business Problems:** BP01, BP02 and BP05.

## 9. Order Payments Collection

**Collection Name:** `order_payments`

**Source File:** `olist_order_payments_dataset.csv`

**Document Count:** 103,886

**Source Fields:** 5

**Granularity:** One document represents an individual payment record associated with an order.

### 9.1 Field Definitions

| Field Name | BSON Type | Description | Key | Missing Allowed | Expected Validation Rule |
|---|---|---|---|---|---|
| order_id | String | Identifier of the associated order | FK / CK | No | Must reference orders.order_id |
| payment_sequential | Int32 | Sequence number of the payment record within an order | CK | No | Positive integer |
| payment_type | String | Payment method used by the customer | NK | No | Must belong to an accepted payment category |
| payment_installments | Int32 | Number of payment instalments | NK | No | Non-negative integer; investigate zero and unusual values |
| payment_value | Decimal128 | Recorded payment amount in BRL | NK | No | Non-negative value; investigate zero amounts |

### 9.2 Expected Payment Categories

| Payment Type | Description |
|---|---|
| credit_card | Credit card payment |
| debit_card | Debit card payment |
| boleto | Brazilian payment slip |
| voucher | Voucher-based payment |
| not_defined | Payment method not defined |

The actual distinct payment categories will be verified during categorical validation.

### 9.3 Composite Business Key

The combination of order_id and payment_sequential is expected to uniquely identify a payment record.

Multiple payment records may be associated with a single order.

### 9.4 Financial Interpretation

Payment values must be distinguished from merchandise prices and freight charges.

Payment instalments must not be interpreted as separate payment documents.

Financial reconciliation must be performed at the order level to avoid inflated monetary totals caused by joining multiple order items with multiple payment records.

### 9.5 Business Applications

- Payment method analysis
- Instalment preference analysis
- Transaction value analysis
- Financial reconciliation
- Supplementary customer purchasing behaviour analysis

**Relevant Business Problems:** BP01, BP04 and BP05.

## 10. Order Reviews Collection

**Collection Name:** `order_reviews`

**Source File:** `olist_order_reviews_dataset.csv`

**Document Count:** 99,224

**Source Fields:** 7

**Granularity:** One document represents a recorded customer review associated with an order.

### 10.1 Field Definitions

| Field Name | BSON Type | Description | Key | Missing Allowed | Expected Validation Rule |
|---|---|---|---|---|---|
| review_id | String | Identifier assigned to a review | CK | No | Non-empty; uniqueness requires assessment |
| order_id | String | Identifier of the reviewed order | FK, CK | No | Must reference orders.order_id |
| review_score | Int32 | Numerical customer satisfaction rating | NK | No | Integer between 1 and 5 inclusive |
| review_comment_title | String | Optional title of the customer review | NK | Yes | Preserve original text when present |
| review_comment_message | String | Optional written customer feedback | NK | Yes | Preserve original text when present |
| review_creation_date | Date | Date when the review survey was created or sent | NK | No | Valid date; assess consistency with order purchase |
| review_answer_timestamp | Date | Date and time when the customer submitted the review | NK | No | Expected to be on or after review creation date |

### 10.2 Customer Satisfaction Classification

| Review Score | Satisfaction Level | Review Category |
|---|---|---|
| 5 | Very satisfied | Positive |
| 4 | Satisfied | Positive |
| 3 | Neutral | Neutral |
| 2 | Dissatisfied | Negative |
| 1 | Very dissatisfied | Negative |

This classification is a project-defined analytical convention.

### 10.3 Review Identification Policy

Neither review_id nor order_id will automatically be assumed to be unique within this collection.

Repeated review identifiers, identical review records and multiple reviews associated with the same order will be assessed separately.

### 10.4 Missing Comment Policy

Missing review titles and messages are acceptable because customers may submit numerical ratings without written feedback.

Valid numerical reviews must not be deleted solely because their textual comments are missing.

### 10.5 Business Applications

- Average customer satisfaction rating
- Positive and negative review rates
- Review score distribution
- Delivery performance and customer satisfaction analysis
- Regional customer satisfaction analysis
- Product category satisfaction analysis

**Relevant Business Problems:** BP02, BP03 and BP05.

**Business Key Validation Update**

The combination of `review_id` and `order_id` has been validated as the logical composite business key of the order_reviews collection.

All 99,224 composite business keys are unique. Neither identifier is individually unique.

All original review documents have been retained. Order-level satisfaction analysis must account for orders associated with multiple reviews.

## 11. Product Category Translation Collection

**Collection Name:** `product_category_translation`

**Source File:** `product_category_name_translation.csv`

**Document Count:** 71

**Source Fields:** 2

**Granularity:** One document is expected to represent one Portuguese-to-English product category mapping.

### 11.1 Field Definitions

| Field Name | BSON Type | Description | Key | Missing Allowed | Expected Validation Rule |
|---|---|---|---|---|---|
| product_category_name | String | Original Portuguese product category identifier | PK | No | Non-empty and unique |
| product_category_name_english | String | English translation of the product category | NK | No | Non-empty English category label |

### 11.2 Translation Policy

Original Portuguese category identifiers will be preserved.

English translations will be used for business reports and MongoDB Atlas Charts wherever appropriate.

Products with missing or unmatched category translations must not automatically be excluded from overall marketplace analysis.

### 11.3 Business Applications

- English-language product category reporting
- Category-wise merchandise sales visualisation
- Category-wise customer satisfaction visualisation
- Business dashboard readability

**Relevant Business Problems:** BP01, BP03 and BP05.

## 12. Logical Collection Relationships

| Source Collection | Source Field | Target Collection | Target Field | Expected Cardinality |
|---|---|---|---|---|
| orders | customer_id | customers | customer_id | One-to-one |
| order_items | order_id | orders | order_id | Many-to-one |
| order_items | product_id | products | product_id | Many-to-one |
| order_items | seller_id | sellers | seller_id | Many-to-one |
| order_payments | order_id | orders | order_id | Many-to-one |
| order_reviews | order_id | orders | order_id | Many-to-one |
| products | product_category_name | product_category_translation | product_category_name | Many-to-one for matched categories |

These relationships represent expected logical cardinalities and remain subject to formal validation.

MongoDB aggregation pipelines using the `$lookup` stage will facilitate cross-collection analysis.

## 13. Business Key Summary

| Collection | Expected Business Key | Expected Uniqueness |
|---|---|---|
| orders | order_id | Unique |
| customers | customer_id | Unique |
| order_items | order_id + order_item_id | Unique combination |
| products | product_id | Unique |
| sellers | seller_id | Unique |
| order_payments | order_id + payment_sequential | Unique combination |
| order_reviews | review_id and order_id | Requires investigation; uniqueness not assumed |
| product_category_translation | product_category_name | Unique |

The customer_unique_id field is used to identify distinct customers across multiple purchases and is not expected to be unique within the customers collection.

## 14. Derived Analytical Metrics

The following metrics will be calculated during the business analysis phase. They are not original source fields.

| Derived Metric | Source Fields | Definition |
|---|---|---|
| Merchandise Sales | price | Sum of eligible order item prices |
| Total Freight Charges | freight_value | Sum of eligible order item freight charges |
| Recorded Payment Value | payment_value | Sum of eligible payment amounts |
| Average Order Value | price, order_id | Merchandise sales divided by distinct eligible orders |
| Delivery Duration | order_purchase_timestamp, order_delivered_customer_date | Elapsed time between purchase and actual delivery |
| Delivery Delay | order_estimated_delivery_date, order_delivered_customer_date | Difference between actual delivery date and estimated delivery date |
| Late Delivery Rate | Delivery Delay | Late delivered orders divided by eligible delivered orders, multiplied by 100 |
| On-Time Delivery Rate | Delivery Delay | On-time or early delivered orders divided by eligible delivered orders, multiplied by 100 |
| Average Review Score | review_score | Mean of valid numerical review scores |
| Positive Review Rate | review_score | Valid reviews rated 4 or 5 divided by all valid reviews, multiplied by 100 |
| Negative Review Rate | review_score | Valid reviews rated 1 or 2 divided by all valid reviews, multiplied by 100 |
| Unique Customer Count | customer_unique_id | Count of distinct eligible customer identifiers |
| Repeat Customer Count | customer_unique_id, order_id | Customers associated with at least two distinct eligible orders |
| Repeat Customer Rate | customer_unique_id, order_id | Repeat customers divided by all distinct eligible customers, multiplied by 100 |
| Average Orders per Customer | order_id, customer_unique_id | Distinct eligible orders divided by distinct eligible customers |
| Financial Reconciliation Difference | price, freight_value, payment_value | Recorded order payment total minus combined order merchandise and freight total |

Final eligibility criteria, date granularity, order status filters and aggregation procedures will be documented alongside the relevant business analysis pipelines.

## 15. General Data Validation Principles

The following principles will guide Phase 5:

- Preserve original source data wherever possible.
- Validate stored BSON data types across all documents.
- Assess null values, absent fields and empty strings.
- Investigate duplicate records before performing deletion.
- Validate expected business key uniqueness.
- Assess numerical ranges and categorical values.
- Validate timestamp consistency.
- Assess cross-collection reference integrity.
- Investigate unmatched product category translations.
- Prevent double-counting during aggregation.
- Perform financial reconciliation at the order level.
- Document all data-quality findings and corrective actions.
- Avoid arbitrary replacement of missing values.
- Distinguish historical associations from causal conclusions.

## 16. Data Dictionary Maintenance

This data dictionary will be updated whenever formal validation identifies differences between expected and actual dataset characteristics.

Any field-level transformations, revised data types, cleaning decisions or derived attributes will be documented to maintain reproducibility.

All database validation operations will be performed using MongoDB Compass.

## 17. Revision History

| Version | Description |
|---|---|
| 1.0 | Initial formal data dictionary covering eight collections and 47 original source fields |

**Current Status:** Initial documentation completed. Comprehensive data validation pending.
