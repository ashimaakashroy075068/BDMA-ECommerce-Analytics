# Revised Analytical Methodology — BP01

## 1. Background

The initial product category performance analysis relied on multiple cross-collection lookup operations within a single aggregation pipeline.

Although Batch B01 was successfully executed and validated, subsequent quarterly and monthly batches exceeded the configured execution time limit of 300,000 milliseconds.

## 2. Methodology Revision

The date-based batch processing approach has been discontinued in favour of a materialization-based analytical architecture.

Intermediate analytical collections will be generated using MongoDB aggregation pipelines and the `$merge` stage.

## 3. Proposed Analytical Collections

| Collection | Purpose |
|---|---|
| `analytics_sales_base` | Store delivered order-item records enriched with order-level information. |
| `analytics_sales_enriched` | Store sales records enriched with product category information. |

## 4. Implementation Principles

- Preserve all eight original source collections.
- Maintain one document per delivered order-item record.
- Avoid unnecessary repetition of cross-collection joins.
- Validate intermediate analytical collections against previously verified sales KPIs.
- Preserve original BSON data types.
- Use analytical collections as reusable sources for subsequent business analysis and dashboard development.
- Perform all database operations using MongoDB Compass.

## 5. Expected Reconciliation Benchmarks

| Metric | Expected Value |
|---|---:|
| Delivered orders | 96,478 |
| Delivered order-item records | 110,197 |
| Merchandise sales (BRL) | 13,221,498.11 |
| Freight value (BRL) | 2,198,275.64 |

## 6. Treatment of Previous Work

The successfully executed Batch B01 aggregation pipeline and its validated results will be retained in the repository as evidence of the initial analytical approach.

Unsuccessful and incomplete batch exports will not be included in the consolidated analysis.

## 7. Limitations

The precise cause of the previous execution timeouts has not been independently established through execution statistics.

Materialization is expected to reduce repeated computational work but requires additional database storage and appropriate write permissions. Its effectiveness will be assessed through execution and reconciliation of the derived collections.

## 8. Implementation Status

- [x] Identify limitations of the original methodology.
- [x] Approve revised analytical methodology.
- [ ] Create sales base analytical collection.
- [ ] Validate sales base analytical collection.
- [ ] Create enriched sales analytical collection.
- [ ] Execute consolidated product category analysis.
- [ ] Document final findings and recommendations.

## 9. Resource-Constrained Methodology Revision

The sales base analytical collection was successfully created and validated with 110,197 delivered order-item records.

However, subsequent item-level product enrichment encountered execution timeouts. A product-level grouping diagnostic also exceeded the aggregation memory limit.

The Allow Disk Use option was unavailable in the current MongoDB Compass environment.

### 9.1 Revised Architecture

The proposed analytics_sales_enriched collection has been discontinued.

The revised methodology will:

- Retain the validated analytics_sales_base collection.
- Reverse the lookup direction from products to analytics_sales_base.
- Use an ascending, non-unique index on analytics_sales_base.product_id.
- Reduce the scope of memory-intensive grouping operations.
- Calculate distinct order counts within each product category.
- Materialize compact category-level analytical summaries.
- Preserve all original source collections.

### 9.2 Proof of Concept

A category-specific diagnostic was successfully executed for beleza_saude (health_beauty).

The diagnostic returned:

- Merchandise sales: BRL 1,233,131.72
- Freight value: BRL 178,957.81
- Distinct category orders: 8,647
- Items sold: 9,465
- Category average order value: BRL 142.61
- Sales contribution: 9.3267%

The calculated average order value and sales contribution were independently verified.

### 9.3 Limitations

Successful execution for one category does not establish execution feasibility for all categories.

Complete financial reconciliation, unmatched product assessment and missing-category treatment remain pending.

The compact category summary collection will be approved only after consolidated validation.

## 10. Workload-Based Category Materialization

### 10.1 Workload Assessment

A product category workload assessment was successfully executed to determine the distribution of product records across categories.

The assessment identified:

- 73 named product categories.
- One missing-category group containing 610 products.
- Three previously materialized categories.
- 70 pending named categories.

### 10.2 Execution Strategy

The remaining categories will be grouped according to their product counts to minimize manual aggregation executions and reduce the likelihood of resource-related failures.

The successful C01 materialization methodology will be reused.

### 10.3 Implementation Principles

- Process each selected category across the complete delivered sales dataset.
- Preserve distinct order counts within categories.
- Use the original Portuguese category name as the materialized document identifier.
- Use $merge to prevent duplicate category summary documents.
- Preserve untranslated category names where English translations are unavailable.
- Assess missing categories and unmatched products separately.
- Reconcile final merchandise sales, freight value and item counts against the validated sales base.

### 10.4 Limitations

Product counts are workload indicators and do not directly represent sales volume, aggregation memory consumption or execution duration.

Successful execution of one category group does not guarantee successful execution of subsequent groups.
