# Business Problem Analysis

## 1. Overview

This phase investigates the Olist Brazilian E-Commerce dataset to identify commercial, operational and customer-related improvement opportunities.

- Database: `olist_ecommerce`
- Analysis Tool: MongoDB Compass
- Visualization Tool: MongoDB Atlas Charts
- Source Collections: 8
- Source Documents: 550,759
- Dataset Status: Conditionally approved for business analysis
- Currency: Brazilian Reais (BRL)

## 2. Business Problems

| ID | Business Problem | Ownership | Status |
|---|---|---|---|
| BP01 | Sales and Product Performance | Member 1 | In Progress |
| BP02 | Delivery and Operational Efficiency | Member 2 | Pending |
| BP03 | Customer Satisfaction and Reviews | Member 3 | Pending |
| BP04 | Customer Purchasing and Retention Behaviour | Member 4 | Pending |
| BP05 | Integrated Marketplace Performance | Collective | Pending |

## 3. Analytical Methodology

- Define business questions and measurable KPIs.
- Execute optimized MongoDB aggregation pipelines.
- Apply approved data treatment and eligibility criteria.
- Export and document actual analytical results.
- Interpret findings and formulate business recommendations.
- Prepare results for MongoDB Atlas Charts visualizations.

## 4. Analytical Conventions

- Merchandise sales exclude freight charges.
- Completed sales analysis considers delivered orders.
- Delivery analysis requires valid relevant timestamps.
- Late delivery classification uses UTC calendar dates.
- Review-level and order-level satisfaction metrics are distinguished.
- Customer retention analysis uses customer_unique_id.
- Collection joins must account for unmatched records and prevent duplicate counting.
- Merchandise values and payment values are reported separately.

## 5. Directory Structure

Each business problem directory contains:

- pipelines/ — Reproducible aggregation pipelines
- results/ — Exported analytical results
- findings.md — Business interpretations and recommendations

## 6. Known Limitations

- Comprehensive cross-collection relationship validation remains deferred.
- Order-level financial reconciliation remains deferred.
- An aggregate financial discrepancy of BRL 165,318.88 remains unresolved.
- Historical findings may not represent current marketplace conditions.
- Statistical associations do not establish causation.

## 7. Implementation Status

- [ ] 6A — Sales and Product Performance
- [ ] 6B — Delivery and Operational Efficiency
- [ ] 6C — Customer Satisfaction and Reviews
- [ ] 6D — Customer Purchasing and Retention Behaviour
- [ ] 6E — Integrated Marketplace Performance
- [ ] 6F — Consolidated Business Analysis Assessment

**Phase 6 Status: In Progress**

**Current Milestone: 6A.1 — Overall Sales KPIs**
