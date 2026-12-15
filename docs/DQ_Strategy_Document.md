# DQ Strategy Document — DQ_Delivery

**Author:** Anastasiia Solodina
**Project:** DQ_Delivery
**Last updated:** 10/12/2026
**Status:** Draft — In Progress

> This document is built incrementally throughout Course 1. Each module adds to a specific section.
> Do not delete the guiding questions — answer them inline, then remove the guidance text in italics once filled in.
> Mentor reviews this document in full at the Phase 1 → Phase 2 checkpoint (end of Block II).

---

## 1. Purpose & Scope

### 1.1 Business Goal

*What is DQ_Delivery and what business problem does the data platform solve? Who uses the Operations Dashboard and what decisions does it support?*

DQ_Delivery is a data platform for Spanish RutaRápida company which shows the monitoring delivery performance, revenue and capacity.
The dashboard is designed for Operations Lead and Finance Lead as well as for business leadership. It monitors deliveries, tracks revenue, cancellations and refunds. Moreover, the platform displays courier workload and allocates resources across regions.

### 1.2 Data Sources in Scope

*List the three source systems and what each one provides. One line per source is enough at this stage*

| Source System | Format | Provides |
|---|---|---|
| CRM | CSV (customers.csv, addresses.csv) | Customer information and their addresses. |
| OMS | JSON (orders.json, order_items.json, order_status_history.json, etc.) | Orders, order items, order status history, courier and product information. |
| PMS | Parquet (payments.parquet, refunds.parquet) | Payment and refund transaction data. |

### 1.3 Project Team & DQE Responsibilities

*Who would realistically be on a team running this kind of pipeline (even if some roles are hypothetical for this training project)? What is the DQE specifically responsible for here — and what is explicitly NOT the DQE's job?*

Team running the DQ_Delivery data platform:
- Data Owner defines business rules, data definitions and priorities.
- Data Engineer manages data ingestion, staging tables and pipeline infrastructure.
- Analytics Engineer builds transformations, curated data models and analytical views.
- Data Quality Engineer (DQE) tests data quality, identifies discrepancies and validates results.
- Operations Lead owns delivery and courier performance requirements.
- Finance Lead owns revenue, refunds, and financial reporting requirements.

DQE is responsible for detecting, prioritizing, validating and documenting data quality issues across the pipeline. DQE tests the quarantine rules, checks whether records are correctly quarantined, verifies that dashboard results meet the documented acceptance criteria and reports discrepancies.

DQE is NOT responsible for defining business rules, deciding business priorities, fixing production bugs and approving on time delivery definition. Data Owner is accountable for on-time delivery definition. Data Engineer is responsible for production fix implementation. Analytics Engineer is responsible for on-time delivery definition. Operations Lead is  accountable for delivery & resource dashboard and ops metrics sign off as well as responsible for consumer on-time delivery definition. Finance Lead is accountable for revenue dashboard and finance metrics sign off.

### 1.4 Definition of "Done"

*What does "this project's data quality work is done" mean? Be specific — not "all bugs fixed," but a real, testable definition for a DQE engagement.*

Data quality work is considered complete when 
- DQE has executed all agreed validation tests
- confirmed that on-time delivery rate reconciled with order_status_history
- verified cancelled and unassigned orders have no records lost
- verified that average orders per courier are consistent with order volume changes
- verified that courier region chart matches courier_productivity ranking
- compared previous-period values are correct in KPIs
- verified that total revenue reconciles with PMS completed payments
- verified that refund rate matches the finance workbook
- confirmed that there is no undisclosed double-counting
- documented any remaining discrepancies with evidence
- Operations Lead approves operational metrics
- Finance Lead approves financial metrics

---

## 2. Acronyms & Definitions

*Business and technical terms specific to this project. Add to this table as new terms appear in later modules — don't try to fill it all in now.*

| Term | Definition |
|---|---|
| DQE | Data Quality Engineer |
| STM | Source-to-Target Mapping |
| Revenue | The money earned from orders. The exact calculation rules, including the treatment of cancelled orders and completed payments |
| Refund | Money returned to a customer, linked to the original payment through payment_id. |
| Cancelled Order | An order whose final status is cancelled. |
| Status 'In transit' | The courier is transporting the order to the customer. |
| Source system | Identifies where the data or record comes from - the system or channel that originally created or sent it. |
---

## 3. Entry & Exit Criteria

### 3.1 Entry Criteria

*Under what conditions does DQ testing start in this project? What needs to exist before you can begin (data availability, environment readiness, documentation)?*

[Your answer]

### 3.2 Exit Criteria

*Under what conditions is testing considered complete for a given scope (e.g., for Phase 1, or for a specific layer)? Include measurable acceptance thresholds where possible, not just "testing is finished."*

[Your answer]

### 3.3 Four Lines of Defense — Mapped to DQ_Delivery

*Map the four lines of defense to the actual DQ_Delivery pipeline. What gets checked at each line?*

| Line of Defense | What It Checks in DQ_Delivery |
|---|---|
| Pre-Screening | |
| 1st Line of Defense | |
| 2nd Line of Defense | |
| 3rd Line of Defense | |

---

## 4. DQ Best Practices for This Project

### 4.1 Profiling Metrics to Track

*Which metrics will you track over time, and why? (e.g., row counts per layer, null rates per critical column, job run times once pipelines run on a schedule)*

[Your answer]

### 4.2 SCD Mapping

*Which tables in DQ_Delivery are candidates for Slowly Changing Dimension tracking? Which SCD type applies, and why?*

[Your answer]

### 4.3 Data Contracts

*What should a Data Contract define before data is accepted into the staging layer? Sketch the shape of a contract for one source (e.g., crm.customers_staging) — fields, types, required/optional, allowed values.*

[Your answer]

---

## 5. Testing Types & Levels

*Which testing types apply to this project, and at what level? Map them to the DQ_Delivery pipeline. If a testing type does not apply to DQ_Delivery, put a dash (—) and briefly explain why.*

| Testing Type | Level | Applies Where in DQ_Delivery | Comment |
|---|---|---|---|
| Data Contract & Schema Validation | | | |
| Business Rules Validation | | | |
| Anomaly & Outlier Detection | | | |
| Data Migration Testing | | | |
| Idempotency Testing | | | |
| Volume Testing | | | |
| Data Masking & Governance | | | |
| Timeliness / SLA Monitoring | | | |
| Smoke Testing | | | |
| Regression Testing | | | |
| Reconciliation Testing| | |

---

## 6. Test Data & Environment (TDM Strategy)

### 6.1 PII Inventory

*List every field across the schema that qualifies as PII. Classify as Sensitive or Non-Sensitive.*

| Table | Field | PII Type |
|---|---|---|
| | | |

### 6.2 TDM Approach

*How will test data be handled for this project? Masking, synthetic generation, or both? Which fields need which approach?*

[Your answer]

### 6.3 Environment Notes

*Local Docker setup specifics relevant to testing — anything a future reader of this document needs to know to reproduce your test environment.*

[Your answer]

---

## 7. DQ Dimensions & Measurement Structure

*For each dimension, identify the most critical fields in DQ_Delivery, define how quality will be measured, and set an acceptable threshold.*

| Dimension | Table | Column | Formula | Threshold | Priority | Comments |
|---|---|---|---|---|---|---|
| Completeness | | | | | | |
| Uniqueness | | | | | | |
| Validity | | | | | | |
| Accuracy | | | | | | |
| Consistency | | | | | | |
| Timeliness | | | | | | |

---

## 8. Test Cases

*Minimum 15 test cases, each traceable to a business rule.*

| ID | Table | Column | DQ Dimension | Business Rule | Expected Result |  Severity |
|---|---|---|---|---|---|---|
| TC-001 | | | | | | |
| TC-002 | | | | | | |

*Add rows as test cases are designed. Each test case implemented in SQL or pytest should reference its ID (e.g., a comment `-- TC-014` in the SQL file).*

---

## Document History

| Date | Module | Change |
|---|---|---|
| | M01 | Initial draft — Section 1 |
