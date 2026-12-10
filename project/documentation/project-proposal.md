# Project Proposal
## Improving E-commerce Marketplace Performance: A MongoDB-Based Investigation of Sales, Delivery Operations and Customer Satisfaction

### 1. Project Overview

This project aims to analyse the business performance of an e-commerce marketplace using MongoDB-based data management, querying and visualisation.

The project uses the Olist Brazilian E-Commerce Public Dataset to investigate five interconnected business problems covering sales performance, delivery efficiency, customer satisfaction, customer retention and overall marketplace performance.

The objective is to derive meaningful business insights from the dataset and translate them into practical recommendations that can help improve marketplace operations and customer experience.

### 2. Project Objectives

1. Analyse sales performance across product categories and geographical markets.
2. Evaluate delivery efficiency and identify patterns associated with delayed orders.
3. Examine customer satisfaction through review scores and their association with delivery performance.
4. Investigate customer purchasing behaviour and repeat-purchase patterns.
5. Integrate the findings to recommend strategic improvements to overall marketplace performance.

### 3. Dataset Description

**Dataset:** Olist Brazilian E-Commerce Public Dataset

**Source:** https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

**Geographical coverage:** Brazil

**Data period:** 2016–2018

The dataset contains anonymised e-commerce information relating to orders, customers, products, sellers, payments, reviews and geographical locations.

The project will initially focus on the following datasets:

- Orders
- Customers
- Order items
- Products
- Sellers
- Order payments
- Order reviews
- Product category name translation

The geolocation dataset may be excluded from the initial analysis because it is not essential to the approved problem statements.

### 4. Approved Business Problem Statements

#### BP01 — Sales and Product Performance

**Business Problem:**

The marketplace needs to understand which product categories and geographical markets contribute most to its sales and identify areas with relatively weak sales performance.

**Key Questions:**

1. Which product categories generate the highest sales value?
2. Which Brazilian states contribute most to sales?
3. How does sales performance vary over time?
4. Are certain product categories particularly strong in specific geographical markets?

**Key Performance Indicators:**

- Total merchandise sales value
- Number of orders
- Number of items sold
- Average order value
- Category-wise sales contribution
- State-wise sales contribution

**Relevant Collections:** Orders, Order Items, Products, Customers and Product Category Translation.

#### BP02 — Delivery and Operational Efficiency

**Business Problem:**

Delivery delays can affect marketplace reliability, operational efficiency and customer experience. The marketplace needs to identify geographical and seller-level patterns associated with delivery delays.

**Key Questions:**

1. What percentage of delivered orders arrive later than estimated?
2. Which states experience the highest delivery delays?
3. What is the average delivery duration?
4. Are there differences in delivery performance across sellers?

**Key Performance Indicators:**

- Average delivery time
- Average delivery delay
- On-time delivery percentage
- Late delivery percentage
- State-wise delivery performance
- Seller-wise delivery performance

**Relevant Collections:** Orders, Customers, Order Items and Sellers.

#### BP03 — Customer Satisfaction and Reviews

**Business Problem:**

The marketplace needs to understand customer satisfaction levels and examine whether delivery performance is associated with customer feedback.

**Key Questions:**

1. What is the distribution of customer review scores?
2. Do late deliveries tend to receive lower review scores?
3. Which product categories receive relatively poor ratings?
4. Which geographical markets have lower customer satisfaction?

**Key Performance Indicators:**

- Average review score
- Percentage of positive reviews (scores 4–5)
- Percentage of negative reviews (scores 1–2)
- Average review score for on-time and late deliveries
- Category-wise average review score
- State-wise average review score

**Relevant Collections:** Orders, Order Reviews, Order Items, Products and Customers.

#### BP04 — Customer Purchasing and Retention Behaviour

**Business Problem:**

The marketplace needs to understand whether customers return to make additional purchases and identify patterns in customer purchasing frequency.

**Key Questions:**

1. What proportion of customers place more than one order?
2. How many customers are one-time purchasers versus repeat purchasers?
3. Which states have a higher proportion of repeat customers?
4. How does purchasing frequency vary across customers?

**Key Performance Indicators:**

- Unique customer count
- Repeat customer count
- Repeat purchase rate
- Average orders per customer
- State-wise repeat purchase rate

**Relevant Collections:** Customers and Orders.

**Important Analytical Consideration:** The `customer_unique_id` field should be used to identify repeat customers rather than `customer_id`, which represents an order-specific customer record.

#### BP05 — Integrated Marketplace Performance and Strategic Recommendations

**Business Problem:**

The marketplace operates across multiple product categories, geographical markets, sellers and customer segments. Its overall performance depends on sales, delivery reliability, customer satisfaction and customer retention.

The objective is to integrate the findings from the four individual investigations to identify the most important commercial and operational improvement opportunities.

**Key Questions:**

1. Which product categories and geographical markets should receive greater business attention?
2. Where should the marketplace prioritise delivery improvements?
3. How is delivery performance associated with customer satisfaction?
4. What do repeat-purchase patterns indicate about customer retention?
5. Which improvements should the marketplace prioritise to improve overall performance?

**Expected Outcome:**

A consolidated set of evidence-based business recommendations covering sales opportunities, delivery operations, customer experience and customer retention.

### 5. Proposed Analytical Approach

The project will follow these stages:

1. **Dataset acquisition:** Obtain the Olist dataset from its published source.
2. **Data understanding:** Examine the structure, fields, formats and relationships of the available datasets.
3. **Data preparation:** Import the required datasets into MongoDB and organise them into appropriate collections.
4. **Data validation:** Identify missing values, duplicate records, inconsistent data types and other quality issues.
5. **Data analysis:** Use MongoDB Compass to execute queries and aggregation pipelines for the approved business problems.
6. **Data visualisation:** Develop interactive dashboards using MongoDB Atlas Charts.
7. **Business interpretation:** Interpret analytical findings and identify meaningful patterns.
8. **Recommendations:** Develop individual and integrated recommendations based on the findings.

### 6. Proposed Technology Stack

- MongoDB Atlas
- MongoDB Compass
- MongoDB Atlas Charts
- GitHub

### 7. Team Responsibilities

The project will be undertaken by four members.

| Responsibility | Ownership |
|---|---|
| BP01 — Sales and Product Performance | Member 1 |
| BP02 — Delivery and Operational Efficiency | Member 2 |
| BP03 — Customer Satisfaction and Reviews | Member 3 |
| BP04 — Customer Purchasing and Retention | Member 4 |
| BP05 — Integrated Investigation | All members |

Each member will be responsible for analysing their assigned business problem and presenting the associated findings. All members will collaborate on the integrated investigation and final recommendations.

### 8. Expected Deliverables

- Dataset documentation and data dictionary
- MongoDB database and collection structure
- Data cleaning and validation log
- Individual business problem analyses
- MongoDB queries and aggregation pipelines
- Analytical outputs and interpretations
- Interactive MongoDB Atlas Charts dashboard
- Integrated business recommendations
- Final project presentation
- GitHub repository documenting project progress

### 9. Analytical Limitations and Considerations

- The dataset represents historical transactions from 2016–2018 and should not be treated as a representation of the current e-commerce market.
- The analysis will identify associations and patterns; it will not claim causation without appropriate evidence.
- Delivery performance calculations will consider only orders with valid delivery dates.
- Repeat purchases will be identified using the unique customer identifier.
- Sales calculations will distinguish merchandise value from freight charges and payment records to avoid double counting.
- Any exclusions, data-quality issues and analytical assumptions will be documented.

### 10. Academic Context

**Course:** Big Data Management and Analytics (BDMA)

**Project Type:** Group Project

**Analytical Platform:** MongoDB

**Project Repository:** GitHub

### 11. Dataset Attribution

The Olist Brazilian E-Commerce Public Dataset is distributed through Kaggle. The dataset's licence and attribution requirements will be acknowledged in the final project documentation. Its use will comply with the applicable licence conditions.
