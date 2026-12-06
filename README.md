# FINAL-CAPSTONE_MOCHEKO
☕ Sizwe Coffee --- Business Performance & Investment Analytics
Data Analytics Capstone Project

Project workflow: Business understanding → Data profiling and
validation → ERD → SQL analysis → Python analysis and venture modelling
→ Power BI dashboard → Board Paper and presentation

---

## 📌 PROJECT OVERVIEW

Sizwe Coffee is a fictional coffee business used for this capstone
project. The project investigates a business situation in which FY2025
revenue increased, but gross margin declined and cash pressure remained
a concern.

The analysis uses the supplied sales, product, customer, receivables,
general-ledger, cost-centre, purchasing, supplier and inventory data to
understand business performance and assess where a proposed R5 million
investment could be directed.

The final output is a decision-support pack for the Finance Director,
Sales Manager and Board. It combines SQL and Python analysis with a
Power BI dashboard, a four-page Board Paper and a 15-minute
presentation.

---

## 🎯 BUSINESS PROBLEMS AND OBJECTIVES

The project investigates:
1. Why did gross margin decline while revenue increased?
2. Which products and sales channels contribute most to revenue and
   gross profit?
3. What do receivables and collection patterns indicate about cash
   risk?
4. What costs sit outside product COGS, and which functions or cost
   centres carry them?
5. Which customer and product opportunity could support further
   investment?
6. How should the proposed R5 million be allocated, monitored and
   controlled?
The analysis distinguishes observed results from estimates and
assumptions. Where the supplied data cannot answer a question reliably,
the limitation is stated.

---

## 🧰 TOOLS AND SKILLS USED

Tools-Databricks SQL - Python, Jupyter notebooks and Pandas -
Matplotlib - Power BI Desktop and DAX - Lucidchart - GitHub

Skills - Data profiling, validation and relational data modelling -
SQL joins, aggregations, CTEs and financial-year analysis - Revenue,
COGS, gross profit and margin analysis - Receivables ageing and
collection analysis - Operating cost and cost-centre analysis -
Python-based financial and scenario modelling - Dashboard development
and data storytelling - Business recommendations, risk assessment and
documentation

---

## 🗃️ DATA AND SCOPE

The capstone dataset contains operational and financial tables covering
sales, customers, products, sales representatives and visits,
receivables, promotions, listing fees, general-ledger transactions,
accounts, cost centres, budgets, supplier invoices and payments,
purchase orders, vendors and inventory snapshots.

The project profiled 18 tables. The principal analysis uses the tables
relevant to each business question. Tables and relationships that could
not support a reliable join or conclusion are documented in the Phase 1
scope and limitations notes.

Financial-year definition: FY2025 is 1 July 2024 to 30 June 2025.
FY2024 is 1 July 2023 to 30 June 2024.

--

### 🧩 Data model and ERD
The ERD documents the key entities and relationships used in the
analysis.

See the [01_ERD] folder for the diagram and Phase 1 scope
notes, including table grain, row counts, key validation, relationship
checks, missing values, exclusions and known integrity gaps.
[01.ERD.pdf](https://github.com/user-attachments/files/35951796/01.ERD.pdf)
[SCOPE NOTES.pdf](https://github.com/user-attachments/files/35951840/SCOPE.NOTES.pdf)




--

## 🧹 DATA QUALITY AND VALIDATION
The profiling and validation work covered row counts, date ranges,
missing values, duplicate checks and relationship integrity.

Key points: - 18 tables were profiled. - 22 direct relationship checks
were validated with no unmatched records in those checks. - AP
invoice/payment matching identified 23 unmatched payment records
totalling approximately R3.72 million. These require reconciliation. -
Sales orders and the AR ledger do not provide a direct order-to-invoice
key. - Purchase orders and AP invoices do not provide a direct join key
suitable for a complete purchase-order-to-invoice match. - Product-level
receivables and a definitive production-capacity ceiling cannot be
established from the supplied fields.

These limitations are retained when interpreting the findings.

--

## 📊 ANALYSIS AND KEY FINDING
### 1. REVENUE GREW,BUT GROSS MARGIN DECLINED
- FY2025 revenue was approximately R480.00 million, up 8.84%
  from FY2024.
- FY2025 gross profit was approximately R158.42 million, up
  3.55%.
- Gross margin declined from 34.69% to 33.00%, a reduction of
  approximately 1.69 percentage points.
- The margin decomposition indicates that the shift in product mix
  towards Bulk Commercial explains almost all of the decline. The
  within-product margin effect was very small.

  ### 2. PRODUCT MIX IS CENTRAL TO THE MARGIN STORY
- Bulk Commercial represented approximately 33.65% of FY2025
  revenue, but only 20.30% of gross profit.
- Its FY2025 gross margin was approximately 19.91%.
- House Blend gross margin was approximately 38.34%.
- Single Origin gross margin was approximately 44.31%.
- Bulk Commercial revenue grew strongly, while the other product lines
  declined in revenue.
This does not mean Bulk Commercial should simply be stopped. Its growth,
pricing, product mix and working-capital requirements need active
management.

### 3. RECIEVABLES  CREATE A  CASH-MANAGEMENT CONCERN
- Outstanding receivables at 30 June 2025 were approximately R88.60
  million.
- Of this amount, approximately R25.90 million was overdue.
- Wholesale accounted for approximately R87.85 million of
  outstanding receivables and had an average collection time of
  68.68 days across settled invoices.
- Subscription outstanding receivables were approximately R0.75
  million, with an average collection time of 3.85 days across
  settled invoices.
The average collection figures use all settled invoices available in the
ledger, not only FY2025 invoices.

### 4. OPERATING AND SERVICE COSTS MATTER
The analysis reviewed operating expenses, employee costs, cost centres,
distribution costs and marketing costs. Distribution costs recorded in
Cost of Sales and Operating Expenses totalled approximately R25.92
million for FY2025.

Shared costs cannot be fully allocated to individual channels from the
available data. Channel contribution measures are preliminary screening
measures, not full net profit.

---

### SQL Analysis

This folder contains the SQL queries used to analyse Sizwe Coffee's business and financial performance.

The queries are organised and commented by analysis phase. They cover data validation, sales and gross-margin performance, product and channel analysis, receivables, operating costs, and the evidence supporting the investment opportunity.

Main file: [02_ANALYSIS (1).html](https://github.com/user-attachments/files/35951995/02_ANALYSIS.1.html)

The queries were executed in Databricks SQL. Their results support the findings presented in the Python analysis, Power BI dashboard and Board Paper.

### PYTHON ANALSYSIS

This folder contains the Python notebook used to explore and analyse Sizwe Coffee's business and financial performance.

The notebook uses Python, Pandas and Matplotlib to organise analysis results, present summary tables and create charts. It supports the interpretation of sales performance, receivables, commercial costs and other key business findings.

Main file: [03_ANALYSIS.ipynb](https://github.com/user-attachments/files/35952028/03_ANALYSIS.ipynb)


The notebook includes explanatory notes and outputs to make the analysis and findings easier to follow.

---

## 💡 VENTURE MODEL AND INVESTMENT OPPORTUNITY
The proposed investment budget is R5,000,000.

The customer reactivation analysis identified an estimated R6.65
million revenue opportunity among customers with declining House Blend
order frequency and no overdue debt at the assessment date.

At FY2025 product margins, the estimated gross profit from full recovery
is approximately R2.55 million

---

### PROPOSED INVESTMENT ALLOCATION

  Investment area                               Allocation
  Subscription customer reactivation            R1,500,000
Wholesale customer recovery                     R500,000
Sales execution and retention                   R750,000
Credit management and collections               R750,000
Supplier and distribution reliability           R750,000
Contingency                                     R750,000
Total                                 R5,000,000

The venture model is maintained in Python notebooks, with assumptions,
allocation, scenarios, quarterly recovery targets, risks and monitoring
controls documented there. This is the analytical format used in the
project; it is not an Excel workbook.

The 2.61-year comparison is a theoretical gross-profit recovery period
based on the base-case annual gross profit. It must not be interpreted
as guaranteed cash payback.
[04.MODEL.ipynb](https://github.com/user-attachments/files/35951876/04.MODEL.ipynb)
[04. MODEL _ASSUMPPTIONS.ipynb](https://github.com/user-attachments/files/35951883/04.MODEL._ASSUMPPTIONS.ipynb)





---

### ⚠️ RISKS AND LIMITATIONS
- Wholesale credit exposure: approximately R25.90 million was
  overdue at 30 June 2025. Wholesale recovery should be selective and
  subject to credit and payment controls.
- Supplier reliability: approximately 65.6% of purchase orders
  were recorded as late, with an average delay of 19.17 days.
- Inventory concentration: Bulk Commercial had average monthly
  inventory of approximately R20.31 million and inventory turnover of
  6.37.
- Cost allocation: shared operating costs cannot be fully
  attributed to channels using the available data.
- Capacity visibility: the supplied data does not establish a
  production-capacity ceiling or link purchase orders to specific
  products and sales locations.
- Receivables by product: the AR ledger does not identify product
  lines, so House Blend-specific receivables cannot be isolated.
The investment should be released in stages and monitored against
revenue, gross profit, cash collected and actual spend. Management
should pause or redirect funding if performance or risk indicators fall
outside agreed limits.

---

### 📈 POWER BI DASHBOARD
The Power BI report contains five pages:
1. Executive Overview --- FY2025 revenue, gross profit, gross
   margin and product/channel performance.
2. Sales Performance --- monthly trends, channel performance and
   House Blend order frequency.
3. Receivables & Cash --- outstanding balances, ageing, overdue
   invoices and collection patterns.
4. Commercial Costs --- operating expenses, employee costs, cost
   centres, distribution and marketing costs.
5. Investment Opportunity --- proposed budget, scenario analysis,
   base-case coverage and investment allocation

   Open (05_Pack.pbix) using Power BI Desktop.

   ### PRESENTATION:
   [07_PRESENTATION.pdf](https://github.com/user-attachments/files/35952136/07_PRESENTATION.pdf)

   


--

### ✅ RECCOMENDATIONS AND CONCLUSION


The evidence indicates that Sizwe Coffee's FY2025 margin decline was
driven primarily by a shift in sales mix towards Bulk Commercial, rather
than a broad deterioration in margins within individual product lines.

The proposed response is to: - Prioritise controlled Subscription
customer reactivation. - Pursue Wholesale recovery selectively, with
stronger credit controls. - Monitor Bulk Commercial margin and inventory
investment. - Improve supplier delivery reliability and monitor
fulfilment risks. - Release the R5 million in stages against measurable
revenue, gross-profit, cash-collection and spend milestones.

The recommendation is conditional on the stated assumptions and data
limitations. Actual performance should be reviewed quarterly, with the
option to pause or redirect investment.

