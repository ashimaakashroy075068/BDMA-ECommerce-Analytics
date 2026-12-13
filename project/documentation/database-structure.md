# Database Structure

## 1. Database Overview

The MongoDB database has been created to store and manage the Olist Brazilian E-Commerce Public Dataset.

**Database Name:** `olist_ecommerce`

**Database Hosting Platform:** MongoDB Atlas

**Database Management Tool:** MongoDB Compass

**Data Source:** Olist Brazilian E-Commerce Public Dataset

**Source URL:** https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## 2. Database Creation

The following activities have been successfully completed:

- MongoDB Atlas environment configured.
- MongoDB Compass installed.
- Connection between MongoDB Compass and MongoDB Atlas established.
- Database `olist_ecommerce` created.
- Initial collection `orders` created.

## 3. Implemented Collection Structure

| Collection Name | Source CSV File | Creation Status | Import Status | Document Count |
|---|---|---|---|---:|
| orders | olist_orders_dataset.csv | Created | Completed | 99,441 |
| customers | olist_customers_dataset.csv | Created | Completed | 99,441 |
| order_items | olist_order_items_dataset.csv | Created | Completed | 112,650 |
| products | olist_products_dataset.csv | Created | Completed | 32,951 |
| sellers | olist_sellers_dataset.csv | Created | Completed | 3,095 |
| order_payments | olist_order_payments_dataset.csv | Created | Completed | 103,886 |
| order_reviews | olist_order_reviews_dataset.csv | Created | Completed | 99,224 |
| product_category_translation | product_category_name_translation.csv | Created | Completed | 71 |
| **Total** | **8 CSV Files** | **Completed** | **Completed** | **550,759** |

All eight planned collections have been successfully created and populated in the `olist_ecommerce` database.

## 4. Database Architecture

### 4.1 Architectural Overview

The project follows a multi-collection document-based database architecture implemented using MongoDB Atlas.

Each selected CSV file from the Olist Brazilian E-Commerce Public Dataset has been imported into a corresponding MongoDB collection.

The architecture preserves the logical separation of orders, customers, products, sellers, order items, payments, reviews and product category translations.

The orders collection serves as the central collection for order-level business analysis.

### 4.2 Logical Collection Relationships

| Source Collection | Related Collection | Linking Field | Expected Relationship |
|---|---|---|---|
| orders | customers | customer_id | One-to-one |
| orders | order_items | order_id | One-to-many |
| orders | order_payments | order_id | One-to-many |
| orders | order_reviews | order_id | One-to-many |
| order_items | products | product_id | Many-to-one |
| order_items | sellers | seller_id | Many-to-one |
| products | product_category_translation | product_category_name | Many-to-one for matched categories |

These relationships represent the expected logical cardinalities of the source dataset and will be formally validated before business analysis.

MongoDB does not automatically enforce these relationships as relational foreign-key constraints.

### 4.3 Important Business Identifiers

| Identifier | Purpose |
|---|---|
| order_id | Identifies an order |
| customer_id | Identifies an order-associated customer record |
| customer_unique_id | Identifies a customer across multiple purchases |
| product_id | Identifies a product |
| seller_id | Identifies a seller |
| review_id | Identifies a review, subject to uniqueness validation |
| product_category_name | Links products to category translations |
| order_id and order_item_id | Expected composite business key for order items |
| order_id and payment_sequential | Expected composite business key for payment records |

### 4.4 Cross-Collection Analysis

MongoDB aggregation pipelines will be used to combine information across collections.

The `$lookup` aggregation stage will facilitate logical joins between related collections.

Additional aggregation stages will be used to filter, group, transform and summarise the data according to the approved business problem statements.

All aggregation pipelines will be developed and executed using MongoDB Compass.

MongoDB Atlas Charts will be used to create business-oriented visualisations and dashboards.

### 4.5 Analytical Integrity

The architecture requires careful handling of one-to-many relationships to avoid duplicate order counts, inflated monetary values and misleading customer satisfaction metrics.

Business key uniqueness, missing references and collection relationship cardinalities will be formally assessed during Phase 5 — Data Cleaning and Validation.

## 5. Naming Conventions

- Database names will use lowercase letters.
- Collection names will follow the snake_case naming convention.
- Original dataset field names will initially be preserved.
- Any field transformations will be documented in the data cleaning and validation log.

## 6. Security Considerations

MongoDB Atlas credentials, database passwords and connection strings will not be stored in the GitHub repository.

## 7. Current Implementation Status

### Phase 4 — Dataset Import

- [x] Dataset downloaded from Kaggle
- [x] Dataset extracted
- [x] MongoDB Atlas connection established
- [x] Database created
- [x] Orders collection created
- [x] Orders CSV file imported
- [x] Orders document count verified
- [x] Customers collection created
- [x] Customers CSV file imported
- [x] Customers document count verified
- [x] Order items collection created
- [x] Order items CSV file imported
- [x] Order items document count verified
- [x] Products collection created
- [x] Products CSV file imported
- [x] Products document count verified
- [x] Sellers collection created
- [x] Sellers CSV file imported
- [x] Sellers document count verified
- [x] Order payments collection created
- [x] Order payments CSV file imported
- [x] Order payments document count verified
- [x] Order reviews collection created
- [x] Order reviews CSV file imported
- [x] Order reviews document count verified
- [x] Product category translation collection created
- [x] Product category translation CSV file imported
- [x] Product category translation document count verified
- [x] All eight selected collections populated
- [x] Consolidated import document count verified

**Phase 4 Status: Completed**

### Phase 5 — Data Cleaning and Validation

- [x] Initial formal data dictionary prepared
- [x] Comprehensive BSON data type validation completed
- [x] Missing values assessed
- [x] Duplicate records assessed
- [x] Business key uniqueness validated
- [x] Numerical ranges and categorical values validated
- [x] Timestamp consistency validated
- [ ] Collection relationships validated — Deferred
- [x] Product category translation coverage assessed
- [x] Aggregate financial reconciliation performed — Discrepancy identified
- [ ] Order-level financial reconciliation — Deferred
- [ ] Required data-cleaning decisions consolidated
- [ ] Data validation log completed
- [ ] Dataset approved for business analysis

**Phase 5 Status: In Progress**

| Data Quality Indicator | Result |
|---|---:|
| Total collections | 8 |
| Total source documents | 550,759 |
| Missing field occurrences | 153,259 |
| Optional blank string occurrences | 29 |
| Explicit null values | 0 |
| Duplicate validated business keys | 0 |
| Numerical and categorical anomaly occurrences | 18 |
| Missing timestamp occurrences | 4,908 |
| Timestamp anomaly occurrences | 1,400 |
| Products with available category translations | 32,328 |
| Products with missing categories | 610 |
| Products with unavailable translations | 13 |
| Overall product translation coverage | 98.11% |
| Category-level translation coverage | 97.26% |
| Total merchandise value (BRL) | 13,591,643.70 |
| Total freight value (BRL) | 2,251,909.54 |
| Total customer payment value (BRL) | 16,008,872.12 |
| Aggregate financial discrepancy (BRL) | 165,318.88 |
| Relative financial discrepancy | 1.04% |
| Source documents preserved | 550,759 |

Missing timestamp and product category occurrences are included in the previously identified missing field occurrences.

Comprehensive cross-collection relationship validation and individual order-level financial reconciliation remain deferred due to aggregation execution time limitations and project timeline constraints.

Aggregate financial reconciliation has identified an unresolved monetary discrepancy. Non-destructive financial treatment decisions have been adopted.

All original source documents have been preserved.

Refer to the [Data Dictionary](data-dictionary.md) and [Data Validation Log](data-validation-log.md) for detailed findings.

**Next Milestone: 5J — Final Data Quality Assessment and Documentation**
