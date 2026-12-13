# MongoDB Atlas Charts and Dashboard Development

## 1. Overview

This directory documents the interactive dashboards developed using MongoDB Atlas Charts for the Olist Brazilian E-Commerce Analytics project.

## 2. Objectives

- Monitor marketplace performance indicators.
- Analyze merchandise sales and product performance.
- Evaluate delivery and operational efficiency.
- Assess customer satisfaction and purchasing behaviour.
- Support integrated business decision-making.

## 3. Technology Stack

- MongoDB Atlas
- MongoDB Compass
- MongoDB Atlas Charts
- GitHub

## 4. Dashboard Development Status

| Dashboard | Business Problem | Target Charts | Status |
|---|---|---:|---|
| BP01 | Sales and Product Performance | 7 | Completed |
| BP02 | Delivery and Operational Efficiency | 5 | Completed |
| BP03 | Customer Satisfaction | 5 | Completed |
| BP04 | Customer Purchasing Behaviour | 4 | Completed |
| BP05 | Integrated Marketplace Performance | 4 | Pending |

Target chart counts may be revised based on analytical feasibility.

## 5. Dashboard Data Sources

Database: olist_ecommerce

| Collection | Documents | Purpose |
|---|---:|---|
| analytics_sales_base | 110197 | Delivered merchandise sales |
| analytics_category_summary | 74 | Product category analysis |
| orders | 99441 | Order and delivery analysis |
| order_reviews | 99224 | Customer satisfaction |
| customers | 99441 | Customer purchasing behaviour |
| order_payments | 103886 | Supplementary payment analysis |

## 6. Development Principles

- Use validated analytical data.
- Maintain consistent KPI definitions.
- Avoid duplicate counting.
- Clearly communicate measurement units.
- Validate chart outputs against aggregation results.
- Document analytical limitations.
- Preserve dashboard screenshots for presentation and reproducibility.

## 7. Completed Dashboards

### BP01 - Sales and Product Performance

- Seven charts successfully created and validated.
- Four KPI cards.
- One monthly sales trend chart.
- One product category ranking chart.
- One product category contribution chart.

[Chart Configurations](BP01-sales-performance/chart-configurations.md)

[Dashboard Screenshot](BP01-sales-performance/screenshots/BP01-Dashboard.png)

### BP02 - Delivery and Operational Efficiency

- Five charts successfully created and validated.
- Three delivery performance KPI cards.
- One order status distribution chart.
- One monthly delivery duration trend chart.
- Average delivery duration: 12.56 days.
- On-time delivery rate: 91.99%.
- Late delivery rate: 8.01%.
- Combined delivery rate reconciled to 100.00%.

[Chart Configurations](BP02-delivery-efficiency/chart-configurations.md)

[Dashboard Screenshot](BP02-delivery-efficiency/screenshots/BP02-Dashboard.png)

### BP03 - Customer Satisfaction

- Five charts successfully created and validated.
- Three customer satisfaction KPI cards.
- One customer review score distribution chart.
- One monthly average customer review score chart.
- Total valid review records: 99224.
- Average customer review score: 4.09 out of 5.
- Positive review rate: 77.07%.
- Neutral review rate: 8.24%.
- Negative review rate: 14.69%.
- Five-star reviews: 57328.
- Satisfaction percentage reconciliation: 100.00%.

[Chart Configurations](BP03-customer-satisfaction/chart-configurations.md)

[Dashboard Screenshot](BP03-customer-satisfaction/screenshots/BP03-Dashboard.png)

### BP04 - Customer Purchasing Behaviour

- Four charts successfully created and validated.
- Three customer purchasing KPI cards.
- One customer segmentation donut chart.
- Total customer records: 99441.
- Total unique customers: 96096.
- Total repeat customers: 2997.
- Total one-time customers: 93099.
- Repeat purchase rate: 3.12%.
- One-time customer rate: 96.88%.
- Average recorded purchases per customer: 1.0348.
- Recorded purchases by repeat customers: 6342.
- Repeat customer share of recorded purchases: 6.38%.
- Customer count and percentage reconciliations: Passed.

The analysis uses customer_unique_id and includes
customer records associated with all order statuses.

[Chart Configurations](BP04-customer-retention/chart-configurations.md)

[Dashboard Screenshot](BP04-customer-retention/screenshots/BP04-Dashboard.png)


## 8. Current Implementation Status

- [x] MongoDB Atlas Charts initialization
- [x] BP01 dashboard development
- [x] BP02 dashboard development
- [x] BP03 dashboard development
- [x] BP04 dashboard development
- [ ] BP05 dashboard development
- [ ] Consolidated dashboard validation

Dashboards completed: 4 out of 5

Charts completed: 21 out of 25 planned charts

Phase 7 Status: In Progress
