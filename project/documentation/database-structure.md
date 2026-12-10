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

## 3. Proposed Collection Structure

| Collection Name | Source CSV File | Creation Status | Import Status |
|---|---|---|---|
| orders | olist_orders_dataset.csv | Created | Completed |
| customers | olist_customers_dataset.csv | Created | Completed |
| order_items | olist_order_items_dataset.csv | Created | Completed |
| products | olist_products_dataset.csv | Created | Completed |
| sellers | olist_sellers_dataset.csv | Created | Completed |
| order_payments | olist_order_payments_dataset.csv | Created | Completed |
| order_reviews | olist_order_reviews_dataset.csv | Created | Completed |
| product_category_translation | product_category_name_translation.csv | Pending | Pending |

## 4. Database Architecture

The project will follow a multi-collection document-based data model.

Each selected CSV file will be imported into a corresponding MongoDB collection.

Relationships between collections will be established using common identifier fields such as:

- `order_id`
- `customer_id`
- `customer_unique_id`
- `product_id`
- `seller_id`
- `product_category_name`

MongoDB aggregation pipelines will be used to combine relevant information across collections wherever required.

## 5. Naming Conventions

- Database names will use lowercase letters.
- Collection names will follow the snake_case naming convention.
- Original dataset field names will initially be preserved.
- Any field transformations will be documented in the data cleaning and validation log.

## 6. Security Considerations

MongoDB Atlas credentials, database passwords and connection strings will not be stored in the GitHub repository.

## 7. Current Implementation Status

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
- [ ] Product category translation collection created
- [ ] Product category translation CSV file imported
- [ ] Product category translation document count verified
- [ ] Data types validated across all collections
- [ ] Collection relationships validated
- [ ] Data quality assessed

This document will be updated as the database implementation progresses.
