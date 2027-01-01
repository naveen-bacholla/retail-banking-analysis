# Retail Banking Data Analysis (SQL, Google BigQuery)

An end-to-end SQL analysis of a retail banking dataset in Google BigQuery. The goal: turn raw customer, account, loan and card data into clear findings and a prioritized action plan for the business.

## Dataset
Nine related tables: `customers`, `accounts`, `branches`, `employees`, `transactions`, `loans`, `loan_payments`, `cards`, `customer_interactions`. The raw data is not included in this repository because it contains personal data (names, SSNs, card numbers).

## What the analysis covers
1. **Exploratory analysis**: schema and data-quality checks, date coverage, account status by branch and type
2. **Customer behavior**: balance-based segmentation, transaction frequency, age groups, top customers, multi-loan borrowers
3. **Branch performance**: accounts opened per year, staff vs. activity, cumulative and year-over-year transaction trends
4. **Financial risk and revenue**: default rates by loan type, estimated interest revenue, loan delinquency (unpaid or 180+ days overdue)
5. **Customer service**: complaint rates by branch, repeat complainers
6. **Card portfolio**: credit utilization, monthly card spend, spend by card and transaction type
7. **Recommendations**: a High / Medium / Low action plan across risk, security, engagement, branches and service

## SQL techniques
CTEs, multi-table joins that avoid fan-out, `CASE` segmentation, conditional aggregation, and window functions (`ROW_NUMBER`, `DENSE_RANK`, `LAG`, running `SUM`). Every question states its assumptions.

## Key findings
- Only 29% of accounts (58 of 200) are active; 69 are frozen and 73 closed.
- Low-balance customers transact less than half as often as high-balance customers (0.71 vs. 1.68 transactions).
- 86% of active loans (55 of 64) are unpaid or more than 180 days overdue.
- 27.5% of customer interactions are complaints, peaking at 46% at one branch.
- SSNs are stored as plain text, so masking them is a top-priority fix.

## Tableau dashboard
_Coming soon: dashboard screenshots and a Tableau Public link._

<!-- ![Dashboard overview](dashboard/overview.png) -->

## Repository structure
```
sql/        SQL queries, one file per analysis section
dashboard/  Tableau dashboard screenshots
report/     Full case study write-up (with personal data masked)
```

## Author
Naveen Bacholla · M.Sc. Data Science, University of Europe for Applied Sciences, Potsdam
