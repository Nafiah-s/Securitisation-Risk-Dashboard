
# Securitisation Risk Assessment Dashboard

## Project Overview

This project is an end-to-end securitisation risk analytics platform built using Microsoft Power BI and advanced DAX. It analyses an assumed banking loan portfolio covering auto loan securitisation data, delinquency snapshots, static pool vintage performance, monthly loss data, tranche waterfall allocation, IFRS 9 ECL, stress testing, and investor reporting.

The goal of this project is to simulate how banks, NBFCs, rating agencies, and investors assess securitised loan pools using data analytics.

---

## Live Dashboard Link

Power BI Live Report:  
[Click here to view the dashboard](https://app.powerbi.com/view?r=eyJrIjoiYzYzNzY1YmQtZTVmYy00ZmE5LThiYmItNjA0NTg4ZDdkMDQ0IiwidCI6IjkzNGJjMDQ5LTIyNWYtNGEzOS04ZDU0LTRlMWQ2ZjJiNjc0YSJ9&pageName=1788c738779408a4ebe9)

---

## Tools & Technologies Used

- Microsoft Power BI
- Power Query
- DAX
- Data Modelling
- Star Schema
- Excel validation
- GitHub documentation

---

## Dataset Used

The project uses assumed bank/SAP-style CSV datasets:

- `auto_loan_securitisation_data.csv`
- `dpd_snapshot_history.csv`
- `dynamic_loss_monthly.csv`
- `static_pool_vintage_data.csv`

These datasets include loan-level information, DPD history, monthly losses, recoveries, prepayments, and vintage/static pool performance.

---

## Data Model

A star schema was created with dimension and fact tables.

### Dimension Tables

- `DimLoan`
- `DimBorrower`
- `DimVehicle`
- `DimGeography`
- `DimDate`
- `DimTranche`

### Fact Tables

- `FactLoanPortfolio`
- `FactMonthlyPerformance`
- `FactDynamicLoss`
- `FactStaticPool`

---

## Key Dashboard Pages

### 1. Executive Summary
Provides a high-level view of portfolio exposure, loan count, ECL, recovery rate, delinquency rate, and stage-wise risk.

### 2. Portfolio Overview
Analyses pool size, geography, vehicle mix, WAC, WAM, WALA, LTV, and CIBIL profile.

### 3. DPD & Delinquency Dashboard
Tracks delinquency distribution, overdue amount, average DPD, and 90+ DPD risk.

### 4. Roll Rate Matrix
Shows monthly migration between DPD buckets and identifies deterioration or cure patterns.

### 5. IFRS 9 ECL Framework
Implements stage classification and expected credit loss monitoring across Stage 1, Stage 2, and Stage 3 loans.

### 6. Vintage / Static Pool Analysis
Analyses cumulative loss rate, default rate, marginal loss rate, and pool factor across vintages.

### 7. Concentration & Stratification
Evaluates exposure concentration by borrower, state, LTV band, and CIBIL score band using HHI, TOPN, and RANKX.

### 8. Waterfall & Tranche Allocation
Models securitisation cashflow allocation across Senior, Mezzanine, and Equity tranches.

### 9. Trigger Status Dashboard
Monitors delinquency trigger, loss trigger, OC trigger, and stressed trigger status using what-if parameters.

### 10. Stress Testing & What-If Analysis
Simulates default shocks, recovery haircuts, prepayment changes, and stress-adjusted ECL.

### 11. Investor Reporting & Data Tape
Provides investor-ready reporting sections and exportable rating-agency style loan tape.

---

## Key DAX Measures

Some important DAX measures created:

- Total Loans
- Total Current Balance
- Total Original Balance
- WAC
- WAM
- WALA
- Weighted Average LTV
- Weighted Average CIBIL
- 90+ DPD Balance %
- Recovery Rate
- Net Loss Rate
- Portfolio ECL
- ECL Coverage Ratio
- HHI
- Top 10 Borrower Exposure
- Waterfall Allocation
- Stressed ECL
- Delinquency Trigger
- Loss Trigger

---

## Advanced DAX Concepts Used

- `CALCULATE`
- `SUMX`
- `DIVIDE`
- `RANKX`
- `TOPN`
- `SWITCH`
- `SELECTEDVALUE`
- What-if parameters
- Dynamic trigger logic
- Stage-wise ECL calculation
- Concentration analysis
- Waterfall allocation logic

---

## Business Insights Covered

- Portfolio exposure and loan quality
- Delinquency bucket movement
- Risk migration using roll rates
- IFRS 9 stage classification
- Expected credit loss monitoring
- Vintage-level loss behaviour
- Borrower and geography concentration risk
- Tranche-wise waterfall allocation
- Trigger breach monitoring
- Stress scenario impact on ECL

---

## Folder Structure

```text
securitisation-risk-dashboard/
│
├── data/
│   ├── auto_loan_securitisation_data.csv
│   ├── dpd_snapshot_history.csv
│   ├── dynamic_loss_monthly.csv
│   └── static_pool_vintage_data.csv
│
├── powerbi/
│   └── securitisation_risk_dashboard.pbix
│
├── images/
│   ├── executive_summary.png
│   ├── dpd_dashboard.png
│   ├── vintage_analysis.png
│   └── stress_testing.png
│
├── docs/
│   ├── dax_measure_dictionary.xlsx
│   └── data_model_diagram.png
│
└── README.md
```

---

## How to Use

1. Clone this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Load the CSV datasets from the `data` folder.
4. Refresh the model.
5. Explore dashboard pages using slicers and navigation buttons.
6. Use what-if parameters to simulate stress scenarios.

---

## Key Learning Outcomes

Through this project, I learned how to:

* Build a Power BI star schema from banking datasets
* Create advanced DAX measures for risk analytics
* Analyse DPD, roll rates, ECL, vintage loss curves, and triggers
* Build waterfall allocation logic for securitisation tranches
* Create investor reporting dashboards
* Convert raw loan data into business-ready insights

---

## Author

**Nafiah S**
Data Analytics | Power BI | SQL | Python | Risk Analytics
