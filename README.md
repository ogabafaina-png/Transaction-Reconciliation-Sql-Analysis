Transaction Reconciliation & System Integrity Analysis — Payments Reconciliation Project

**Author:** Ogaba Faina Ogenyi
**Date:** 2026-11-30

## Project Background

A payments company is facing customer complaints, settlement discrepancies with its banking partners and troubling audit findings. Transactions flow through five systems: the mobile app, Banklink (the bank transfer gateway), NIBBS (the final settlement system), and two utility providers, CoralPay and IRecharge.

Bank transfers should follow one path: app to Banklink to NIBBS. Utility purchases should reach the app and exactly one provider. This project uses SQL to reconcile the five systems, identify where transactions are failing, compare the reliability of each partner, estimate the financial exposure and recommend practical actions.

## Project Objective

The analysis aims to:

- Verify that every bank transfer flows from the app through Banklink to NIBBS.
- Detect ghost transactions that appear downstream without an app record.
- Identify customers charged twice, or not served, for utility payments.
- Check that transaction statuses and amounts agree across systems.
- Compare the reliability of Banklink, NIBBS, CoralPay and IRecharge.
- Estimate the money lost per day.
- Find out when reconciliation issues are most common.
- Recommend practical actions based on the data.

---

## Dataset

Five CSV files covering 1 January 2024 to 30 December 2025 (730 days):

- app_transactions.csv (80,000 records)
- banklink_transactions.csv (39,142 records)
- nibbs_transactions.csv (36,625 records)
- coralpay_transactions.csv (19,819 records)
- irecharge_transactions.csv (18,961 records)

The datasets contain transaction and settlement information, including:

- Transaction Reference (txnRef / merchantRef)
- Transaction ID
- Transaction Type
- Service Type
- Provider
- Amount
- Status
- Date and Time
- Settlement Date

---

## Analysis Features

**Key Performance Indicators**

- Total Transactions: 80,000
- Bank Transfer Completion Rate: 87.0%
- Overall Problem Rate: 9.01%
- Estimated Daily Loss: ₦336,783 to ₦345,653

**Reconciliation Checks**

- Forward flow of bank transfers (app, Banklink, NIBBS)
- Reverse flow and orphaned records
- Utility duplicates, missing payments and wrong routing
- Status and amount consistency across systems

**Business Measures**

- Success rates by system and provider
- Value of every reconciliation gap
- Problem rates by weekday, month, hour and daily volume



## Key Findings

**1. Only 87% of bank transfers complete the full path**

Of 40,054 transfers started in the app, only 34,862 completed the app, Banklink and NIBBS path. This means about one transfer in eight does not finish.

- Reached Banklink: 38,002 (94.9%)
- Never reached Banklink: 2,052 (₦52.65M), of which 1,739 were shown as successful in the app (₦45.01M)
- Banklink transactions that never reached NIBBS: 3,235 (₦82.54M)

The 20 largest missing transfers are all marked successful and sit just under ₦50,000.

**2. Ghost transactions sit downstream with no app record**

- Banklink records with no app record: 1,140 (₦27.99M)
- NIBBS records with no Banklink record: 718 (₦18.36M)

The 718 NIBBS records bypassed Banklink, which should be impossible, and they succeed only about 50% of the time. This points to a possible fraud or data integrity incident.

**3. Utility routing works, but purchases go undelivered and CoralPay double-charges**

- Purchases in both providers: 0
- Purchases sent to the wrong provider: 0
- Purchases in neither provider: 2,016 (₦49.19M), made up of IRecharge 1,214 and CoralPay 802
- CoralPay double charges: 93 (₦2.40M)
- Provider records with no app record: 757

**4. Statuses disagree across systems, but amounts never do**

- App successful, Banklink failed: 922 (₦23.40M)
- Banklink successful, NIBBS failed: 522 (₦13.11M)
- Utility status mismatches: 1,169 (CoralPay 537, IRecharge 632)
- Total status discrepancies: 2,613 (₦65.55M)

Nearly every mismatch is app successful against partner failed, which suggests the app may mark success before the partner confirms. This is a hypothesis, not a proven cause. Every amount matches across all five systems, so no money is altered in transit.

**5. IRecharge and NIBBS are the weakest partners**

- Banklink success rate: 81.57%
- NIBBS success rate: 79.48%
- CoralPay success rate: 81.70%
- IRecharge success rate: 81.12%

IRecharge loses more purchases (6.1% against 4.0% for CoralPay) and has more status mismatches (632 against 537). CoralPay is the only provider that double-charges.

**6. The financial exposure is about ₦337,000 to ₦346,000 per day**

The five exposure categories add up to ₦252.33M over 730 days, about ₦345,653 per day. After removing overlaps between categories (calculated outside MySQL from the same files), the exposure is about ₦245.85M, or ₦336,783 per day. The ghost transactions (₦46.35M) come on top.

**7. Failures are steady and not tied to timing**

- Weekday problem rate: 8.53% to 9.27%
- Monthly problem rate: 8.51% to 9.62%
- Hourly problem rate: 7.93% at midnight to 9.83% at 5 pm
- Daily volume bands: 8.80% to 9.18%

About 9% of transactions have a problem whatever the period, which suggests a constant hand-over fault, not a capacity or maintenance problem.

---

## Recommendations

**1. Resolve customer money first**

Reverse or complete the 1,739 transfers shown as successful that never reached Banklink (₦45.01M) and the 922 that Banklink marks as failed (₦23.40M). Refund the 93 CoralPay double charges (₦2.40M).

**2. Escalate to the partners**

Raise the 3,235 transactions stuck between Banklink and NIBBS (₦82.54M) with both partners and invoke SLA clauses where they apply. Escalate to IRecharge first for the 1,214 undelivered purchases and 632 status mismatches, and require CoralPay to fix its double charging.

**3. Investigate the ghost transactions**

Hand the 1,858 ghost transactions (₦46.35M) to Risk and Compliance, prioritising the 718 that bypassed Banklink, as a possible fraud or data integrity incident.

**4. Fix the status hand-over**

Test whether the app marks transactions successful before the partner confirms. Where it does, show customers a pending status until confirmation arrives.

**5. Build an automated daily reconciliation**

Match app, Banklink, NIBBS and provider records every day, with alerts for missing records, duplicates and status disagreements. Because failures are steady and not load-driven, better controls and monitoring will help more than extra capacity.

**6. Improve the data**

The extracts contain no customer identifiers, so the affected customers and their demographics cannot be reported. Add a customer identifier to future extracts.

---

## Tools & Techniques

- MySQL and MySQL Workbench
- Data loading with LOAD DATA INFILE and row-count validation
- Joins, LEFT JOIN with IS NULL, and NOT EXISTS checks
- Conditional aggregation with SUM(CASE ...)
- CTEs and the NTILE window function
- Descriptive analytics and KPI development
- Executive presentation design

---

## Project Files

- Transaction_Reconciliation_Analysis.pdf — SQL analysis and query results
- Transaction_Reconciliation_Presentation.pdf — Executive presentation summarizing findings and recommendations
- README.md — Project documentation

---

## How to Run / View

1. Open Transaction_Reconciliation_Presentation.pdf for the executive summary of findings and recommended actions.
2. Open Transaction_Reconciliation_Analysis.pdf to see the SQL queries and their results.
3. To reproduce the analysis, create a MySQL database, create one table for each of the five CSV files, and load the files with LOAD DATA INFILE.
4. Run the queries in order and compare each result with the findings above.

---

## Contact

Ogaba Faina Ogenyi
Email: Ogaba.faina@gmail.com

