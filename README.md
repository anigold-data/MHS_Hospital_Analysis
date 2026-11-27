# MHS Hospital Performance Dashboard

This is a Power BI project built on synthetically generated hospital operations dataset for a fictional NHS-style organisation, Greenfield Valley Trust. It covers building a star schema, developing DAX measures and producing a five-page board report that illustrates the trust perfomance in every ramification.

The idea behind the project was to build something that closely reflects the type of performance reporting an acute NHS Trust would prepare for its board. I wanted to go beyond a typical dashboard by incorporating measures and visualisations commonly used in NHS performance reporting, including performance targets, RAG ratings, year-on-year comparisons, Statistical Process Control (SPC) charts and funnel plots.

---

## 1. Project overview

The dataset covers four calendar years (2022 to 2025) and follows one trust across its main activity areas:

- Inpatient admissions
- A&E attendances
- Outpatient appointments
- Referral to treatment (RTT) pathways
- Daily bed occupancy by department
- Monthly staffing by department

The data is completely synthetic. No real patients, staff or organisations are represented, and the trust name is fictional. Furthermore no PII either fictional or real are included in the dataset

The project component includes:

- A Power BI star schema
- Power Query steps for typing and preparing each table
- DAX measures for activity, quality, capacity, workforce and finance
- Year-on-year(YoY) comparison measures built on a single reusable period check. The period label is intended to dynamically indicate the year(s) under consideration.
- SPC (statistical process control) and funnel plot measures.
- Conditional formatting measures for status colours and card notes
- Dynamic page headers and footnotes that utilizes the dynamic period label measures.

Full analysis of what the report shows is kept separate, in [`docs/analysis.md`](docs/analysis.md).

**Owner:** Opeyemi Aniwura, Data Analyst, AWS Solutions Architect Associate, OCI Cloud Solutions Architect Associate.

---

## 2. Technical requirements

| Layer | Tool |
|---|---|
| Data generation | Python (pandas, NumPy), fixed random seeds |
| Data preparation | Power Query |
| Semantic model | Power BI Desktop |
| Calculations | DAX |
| Validation | T-SQL (SQL Server) cross-checks against Power BI measures |
| Version control | Git / GitHub |

---

## 3. Repository structure

```
MHS Hospital Performance/
├── data/
│   ├── dim_date.csv
│   ├── dim_department.csv
│   ├── dim_doctor.csv
│   ├── dim_patient.csv
│   ├── fact_admissions.csv
│   ├── fact_ae_attendances.csv
│   ├── fact_outpatient.csv
│   ├── fact_rtt_referrals.csv
│   ├── fact_bed_occupancy.csv
│   └── fact_staffing.csv
├── model/
│   ├── Hospital_Data.Report/
│   ├── Hospital_Data.SemanticModel/
│   └── Hospital_Data.pbix
├── images/
│   ├── MHS_Logos/
│   ├── data_model.png
│   ├── erd.png
│   ├── capacity.png
│   ├── executive.png
│   ├── emergency.png
│   ├── workforce.png
│   ├── equity.png
│   └── dax_measures.png
├── docs/
│   ├── analysis.pdf
│   ├── data-dictionary.md
│   ├── measures.md
│   └── analytical_summary.md
└── README.md
```

---

## 4. Data

### Tables

| Table | One row is | Rows |
|---|---|---:|
| dim_date | a calendar day | 1,461 |
| dim_department | a hospital department | 10 |
| dim_doctor | a doctor | 100 |
| dim_patient | a patient | 15,000 |
| fact_admissions | an inpatient stay | 57,580 |
| fact_ae_attendances | an A&E attendance | 91,000 |
| fact_outpatient | an outpatient appointment | 117,500 |
| fact_rtt_referrals | a referral-to-treatment pathway | 52,000 |
| fact_bed_occupancy | a department on a day | 14,610 |
| fact_staffing | a department in a month | 480 |

Column-by-column documentation is in [`docs/data-dictionary.md`](docs/data-dictionary.md).


#### Tables created in Power BI

Some tables were not loaded from the CSV files, rather they were created inside the model.
 Table | Created with | Purpose | Relationships |
|---|---|---|---|
| dim_triage | DAX calculated table | Names and sort order for A&E triage categories 1 to 5 | Filters fact_ae_attendances on TriageCategory |
| Finance Bridge | Enter data | Rows for the waterfall chart: Income, Pay Cost, Non-Pay Cost, Surplus/Deficit | None |
| KPI Scorecard | Enter data | KPI names, display order and direction (higher or lower is better) for the scorecard table | None |


### How the data was generated

The tables were built with Python scripts using fixed random seeds, so the files can be recreated. The generator applies seasonal and weekday patterns, age and department effects, and year-to-year trends so the data behaves like operational data rather than uniform noise.

The work was done in stages, and each stage has its own script:

1. `gen.py` creates the base dataset for 2023 to 2025.
2. `gen_2022.py` appends 2022 without changing any existing row.
3. `fix_cost.py` rebuilds the admission cost column so cost varies by department, admission type, length of stay and year.
4. `fix_staffcost.py` rebuilds staff cost so it sits inside total cost, as it does in a real trust.

---

## 5. Data model

A star schema with dimension tables filtering the fact tables.

| Dimension | Filters |
|---|---|
| dim_date | admissions, A&E, outpatient, RTT, bed occupancy, staffing |
| dim_department | admissions, bed occupancy, staffing, dim_doctor |
| dim_doctor | admissions |
| dim_patient | admissions, A&E, outpatient, RTT |
| dim_triage | A&E, outpatient |

### Modelling decisions

- `fact_admissions` has two dates. `AdmissionDate` is the active relationship to `dim_date` and `DischargeDate` is inactive. However, it is used through `USERELATIONSHIP` where needed.
- `fact_staffing` joins to `dim_date` on `MonthStart`. Staffing is a monthly snapshot, so FTE measures are averaged across months and never summed.
- `fact_ae_attendances` has no department key. A&E is reported for the whole trust.
- `fact_outpatient` and `fact_rtt_referrals` carry a specialty, not a department key.
- Pay cost is an inherent component of total cost and should not be added again when calculating the total cost
- Emergency Medicine is excluded from pay-share ratios because its staff also cover A&E, which has no income in this dataset.
- Financial figures covers inpatient activity only meaning it only records income from treatment only.

---

## 6. DAX measures

The extended list of measures are stored in a `_Measures` table with full definitions included in [`docs/measures.md`](docs/measures.md). Year on year calculations to capture yearly changes are also included in the doc.

### A&E

- Total A&E Attendances
- 4-Hour Compliant Attendances
- 4-Hour Performance %
- Avg Mins to Triage
- Avg Mins to See Doctor
- 12-Hour Breaches
- LWBS %
- A&E Admission Conversion %

### Inpatient activity and quality

- Total Admissions
- Emergency Admissions and Emergency Admission %
- Total Bed Days
- Avg Length of Stay
- 30-Day Readmission Rate %
- Mortality Rate %

### Capacity

- Bed Occupancy %
- Days Safe, Days Watch, Days Unsafe
- Days Above 92% Occupancy
- Delayed Discharge Rate %
- Bed Turnover Rate

### Waiting times and outpatients

- Waiting List Size
- 18-Week RTT %
- 52-Week Breaches
- DNA Rate %
- DNA Gap (pts)

### Workforce

- Vacancy Rate %
- Avg Sickness Rate %
- Staff Turnover % and Staff Turnover % (Rolling 12M)
- Staff Incidents and Staff Incident Rate
- Agency Spend and Agency Spend % of Pay

### Finance

- Total Income
- Total Cost
- Surplus / Deficit
- Inpatient Margin %
- Pay Cost, Non-Pay Cost and Pay Cost % of Total Cost

### Patient experience

- Satisfaction Responses
- Response Rate %
- % Satisfied (4-5)
- Avg Satisfaction

### Time intelligence

- Period Comparable
- Same period last year versions of the main measures
- Year-on-year variance measures (percentage points for rates, percent change for counts and amounts)
- 3-month rolling average

### Statistical charts

- Sickness Mean, Std Dev, Upper Limit and Lower Limit
- Readmission Mean, Upper Limit and Lower Limit
- Readmission Trust Rate and Readmission Funnel Z

### Presentation

- Colour measures for card values, reference labels and charts
- Card note measures
- Dynamic page header and footnote measures
- Target and threshold constants

---

## 7. Report pages

| Page | Question it answers |
|---|---|
| Performance Summary | How is the trust performing against its main targets? |
| Urgent & Emergency Care | How does A&E perform, and how does that vary over time? |
| Acute Capacity and Flow | How do admissions relate to bed capacity? |
| Workforce and Finance | How do staffing and cost relate? |
| Equity and Quality | Is care safe, effective and fair? |

A dashboard preview is in [`docs/MHS_Dashboard.pdf`](docs/MHS_Dashboard.pdf).

---

## 8. Report design conventions

### Variance rules

- Rates are compared in percentage points(pp), counts and amounts in percent change.
- A comparison only appears when the current period and the prior-year period contain the same number of months, and a single year is selected. Otherwise the card shows "Select a year to compare".
- A small tolerance treats very small movements as no change.

### Status colours

- Green and red are used only for status, to indicate the trust's perception of postive and negative impacts/changes respectively. Neither colour is used to display ordinary data.
- A darker amber is used to indicate areas that may need attention or closer monitoring.
- Every colour has a written label beside it, so the meaning does not depend on colour alone.

### Targets and thresholds

| Measure | Value used | Source |
|---|---|---|
| A&E 4-hour performance | 95% standard, 78% interim target | NHS England |
| 18-week RTT | 92% standard, 65% interim target | NHS England |
| 52-week waits | No target used | NHS England |
| Bed occupancy | 85% safe level, 92% limit | Common benchmarks(not NHS standards) |
| DNA, satisfaction, response rate, staff incidents, margin | Local targets set for this report | Hypothetical |

Interim targets change from year to year and should be checked against current NHS England guidance before the report is reused. 

### Statistical methods

- SPC charts use Mean + 2σ and Mean - 2σ of the monthly values, with the number of standard deviations
- Funnel plots compare each department with the trust rate, using 95% and 99.8% limits.

---

## 9. Assumptions and known limitations

- The data was created for demonstration and analysis purposes, it wasn't sourced from a real NHS Trust. In light of this, the dashboard only demonstrates how performance could be monitored, rather than reporting the actual performance of a hospital.
- Mortality and readmission rates have not been adjusted to account for differences in the types of patients treated or the complexity of their conditions.
- Not every patient completes a satisfaction survey and this only mean that the results only represent people who chose to respond. However, to avoid drawing conclusions from very small samples, results with fewer than 30 responses are hidden.
- The dataset contains agency hours but does not contain the actual amount paid to agency staff. To calculate the agency spend, an assumed hourly rate is multiplied by the number of agency hours.
- The financial analysis only considers income and costs associated with inpatient services. It does not include other areas of the Trust activity, such as outpatient services, A&E or other hospital operations. As a result, the margin shown on the dashboard should not be interpreted as the Trust's overall profit or financial position.
- The admissions data covers records up to 31 December 2025. Hospital stays that continued beyond this date are not included.
- The RAG (Red, Amber, Green) colours are bintended to help identify whether performance is good, requires attention or is performing poorly. The RAG thresholds used are based on local assumptions for this report, except where recognised NHS targets have been used.
---

## 10. Documentation

Additional files in the `docs` folder:

- `data-dictionary.md` has the columns for every table
- `measures.md` has the definition and purpose of each DAX measure
- `analysis.md` has the findings from the report
- `project_plan.md` has the project planning
- `erd.png` shows the data model

---

## 11. Author

**Opeyemi Aniwura**

AWS Solutions Architect Associate  
OCI Cloud Solutions Architect Associate  
Data Analyst
