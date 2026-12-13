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

| Business Problem | Dashboard | Planned Charts | Completed Charts | Status |
|---|---|---:|---:|---|
| BP01 | Sales and Product Performance | 7 | 7 | Completed |
| BP02 | Delivery and Operational Efficiency | 5 | 5 | Completed |
| BP03 | Customer Satisfaction | 5 | 5 | Completed |
| BP04 | Customer Purchasing Behaviour | 4 | 4 | Completed |
| BP05 | Integrated Marketplace Performance | 4 | 4 | Completed |
| **Total** | **5 Dashboards** | **25** | **25** | **Completed** |

All five business problem dashboards have been
successfully implemented and validated using
MongoDB Atlas Charts.

**Dashboard completion: 100%**

**Chart completion: 100%**

## 5. Dashboard Data Sources

Database: olist_ecommerce

| Collection | Documents | Purpose |
|---|---:|---|
| analytics_sales_base | 110197 | Delivered merchandise sales |
| analytics_category_summary | 74 | Product category analysis |
| analytics_delivery_review_summary | BP05 | Integrated delivery punctuality and customer satisfaction metrics |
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

### 7.5 BP05 - Integrated Marketplace Performance

**Status:** Completed and Validated

**Total Charts:** 4

**Chart Identifiers:** CH22-CH25

#### Dashboard Components

| Chart ID | Chart Title | Chart Type |
|---|---|---|
| CH22 | Total Merchandise Sales (BRL) | Number |
| CH23 | Repeat Purchase Rate (%) | Number |
| CH24 | Average Review Score by Delivery Status | Grouped Column |
| CH25 | Negative Review Rate by Delivery Status (%) | Grouped Column |

#### Key Business Results

| Metric | Result |
|---|---:|
| Total merchandise sales | R$13,221,498.11 |
| Repeat purchase rate | 3.12% |
| On-time delivery average review score | 4.29 |
| Late delivery average review score | 2.54 |
| On-time delivery negative review rate | 9.19% |
| Late delivery negative review rate | 54.59% |
| Average review score gap | 1.75 points |
| Negative review rate ratio | 5.94 times |
| Negative review rate difference | 45.40 percentage points |

Late deliveries account for approximately 8.01%
of eligible delivered orders but 33.74% of
negatively reviewed orders within the integrated
analytical population.

The dashboard integrates findings from the four
individual business problems and introduces a
cross-collection analysis of delivery punctuality
and customer satisfaction.

The observed association does not establish
causation.

#### Documentation

- [Chart Configurations](BP05-executive-overview/chart-configurations.md)
- [Dashboard Screenshot](BP05-executive-overview/screenshots/BP05-Dashboard.png)

#### Dashboard Preview

![BP05 Integrated Marketplace Performance Dashboard](BP05-executive-overview/screenshots/BP05-Dashboard.png)

## 8. Current Implementation Status

### Dashboard Development Checklist

- [x] Dashboard development documentation initialized
- [x] Analytical data sources configured
- [x] BP01 - Sales and Product Performance
- [x] BP02 - Delivery and Operational Efficiency
- [x] BP03 - Customer Satisfaction
- [x] BP04 - Customer Purchasing Behaviour
- [x] BP05 - Integrated Marketplace Performance
- [x] All 25 charts created
- [x] All chart results validated
- [x] All dashboard layouts finalized
- [x] All dashboard configurations documented
- [x] All five dashboard screenshots uploaded
- [x] Integrated analytical results documented
- [x] Dashboard documentation finalized

### Final Dashboard Development Summary

| Metric | Result |
|---|---:|
| Individual business problems | 4 |
| Shared group business problems | 1 |
| Planned dashboards | 5 |
| Completed dashboards | 5 |
| Planned charts | 25 |
| Completed charts | 25 |
| Dashboard screenshots | 5 |
| Original MongoDB collections | 8 |
| Analytical MongoDB collections | 3 |
| Total MongoDB collections | 11 |
| Dashboard completion | 100% |
| Chart completion | 100% |

All planned dashboards have been implemented using
MongoDB Atlas Charts within the approved accelerated
analytical scope.

Detailed analytical dimensions deferred under the
accelerated scope remain documented as limitations.

**Phase 7 Status: Completed**

**Next Phase: Phase 8 - Consolidated Business Insights
and Strategic Recommendations**
