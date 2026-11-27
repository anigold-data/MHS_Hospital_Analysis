# Hospital trust performance dashboard (Power BI)

This report presents an analysis of hospital trust performance over a four-year period (2022–2025) using Power BI. The analysis focuses on key areas of hospital operations, including urgent and emergency care, bed capacity, workforce, financial performance and patient outcomes. The report outlines the data preparation process, explains the purpose of each dashboard page and discusses the key findings, performance trends and areas of concern identified during the analysis.

The analysis is based on a synthetic dataset generated specifically for this project to reflect typical hospital operations. Although the data does not represent an actual hospital trust, the analytical methods and reporting techniques demonstrate how healthcare data can be used to assess operational performance and support informed decision-making.

## Contents

1. [Data and preparation](#data-and-preparation)
2. [Data model](#data-model)
3. [Dashboard pages](#dashboard-pages)
4. [Headline findings](#headline-findings)
5. [Why the margin is falling](#why-the-margin-is-falling)
6. [What drives each outcome in 2025](#what-drives-each-outcome-in-2025)
7. [Recommendations](#recommendations)
8. [Limitations](#limitations)
9. [Validation](#validation)
10. [Glossary](#glossary)

## Data and preparation

The source data consists of a collection of CSV files covering the period from January 2022 to December 2025. Despite the source data being described as clean, each file was imported into Power Query and subjected to a series of data quality checks to ensure its accuracy, consistency and suitability for analysis before being loaded into the data model.

The following data quality checks were carried out:

1. Duplicates removed in Power Query.
2. Data types checked and corrected. For example, `MonthNum` in `dim_date` was changed to text so charts don't sum it.
3. Missing values checked with Power Query's column distribution and column profile views.
4. New columns added where they made the report easier to read or link:
   - `dim_date`: three-letter month names, a `MonthStart` column for monthly calculations, and `MonthDay` so slicers can drill down to day level.
   - `fact_admissions`: date key columns for `AdmissionDate` and `DischargeDate`, used for one active and one inactive relationship to `dim_date`.
   - `ArrivalDateTime` split into separate date and time columns. A combined date-time down to the second has millions of unique values, and Power BI's VertiPaq engine compresses columns by how many unique values they hold, so splitting it shrinks the model. A start-of-hour column was then taken from the time for charting.
   - `fact_outpatient`: an `AppointmentDateKey` column to link to `dim_date`.
   - `fact_rtt_referrals`: `TreatmentDateKey` and `ReferralDateKey` columns for one-to-many relationships with `dim_date`.

## Data model

Fact tables loaded from CSV:

| Table | What one row is |
|---|---|
| `fact_admissions` | An inpatient stay |
| `fact_ae_attendances` | An A&E attendance |
| `fact_outpatient` | An outpatient appointment |
| `fact_rtt_referrals` | A referral-to-treatment pathway |
| `fact_bed_occupancy` | Beds available and occupied for a day |
| `fact_staffing` | Monthly staffing figures by department |

To support the analytical and reporting requirements of the project, three additional tables were created directly within Power BI rather than imported from the source CSV files:

| Table | How it was made | What it's for | Linked to the model? |
|---|---|---|---|
| `dim_triage` | DAX calculated table | Names and sort order of the five A&E triage categories, so they display in the right order and can filter A&E data | Yes, to `fact_ae_attendances` on `TriageCategory` |
| Finance Bridge | Enter Data in Power Query | The four bars of the waterfall chart: Income, Pay Cost, Non-Pay Cost, Surplus/Deficit | No, used only by the visual |
| KPI Scorecard | Power Query | KPI names, display order, and whether higher or lower is better | No, used only by the visual |

The KPI scorecard is supported by five DAX measures: Scorecard Actual, Scorecard Target, Scorecard Change (pp), Scorecard Status and Scorecard Colour. These measures display the actual KPI value, the applicable target, the change in performance in percentage points, the performance status and its corresponding colour.

## Dashboard pages

All report pages include year, month and day slicers to allow users to analyse performance across different periods. Where relevant, additional slicers are provided to filter data by department and hospital site (Main or Community).
Page headers dynamically reflect the selected year, while footnotes provide a reference to the key measures used on each page. Where a year-on-year comparison is presented for a single period, 2025 is used as the reporting year and

| Page | What it covers |
|---|---|
| Performance Summary | Admissions, bed occupancy, 18-week RTT, A&E 4-hour performance, surplus/deficit, satisfaction, and an eight-row Trust scorecard |
| Urgent & Emergency Care | A&E attendances, 4-hour performance by triage category and arrival time, 12-hour breaches, left-without-being-seen, time to doctor, admission conversion |
| Acute Capacity and Flow | Occupancy by month and department, days above 92%, emergency admissions, length of stay, bed turnover, delayed discharges |
| Workforce and Finance | Vacancy, turnover, sickness, staff incidents, inpatient margin, income-to-surplus waterfall, vacancy against agency spend |
| Equity and Quality | Mortality, 30-day readmission (with a funnel plot), DNA rate and the gap between most and least deprived patients, survey response and satisfaction |

## Headline findings

## Key Findings

1. **Persistent underperformance against the A&E 4-hour target:** The Trust failed to achieve the 78% interim target throughout the four-year period, recording annual performance figures of 62.1%, 57.4%, 56.7% and 56.9%, respectively. The highest monthly performance recorded was 69.6%. Performance was particularly poor during the winter months of 2025, ranging between 47.7% and 49.2%.

2. **Seasonal pressure on bed capacity:** Although average bed occupancy stood at 85.1% in 2025, occupancy consistently ranged between 99.2% and 99.3% from December to February. Approximately 90 days each year recorded occupancy above the 92% threshold. In contrast, daily occupancy remained at or below 85% throughout the summer months of June to August.

3. **Deteriorating inpatient financial performance:** The inpatient deficit increased consecutively over the four-year period, from £2.5 million in 2022 to £3.4 million in 2023, £4.8 million in 2024 and £5.35 million in 2025. The corresponding margin declined from −5.3% to −9.5%, reflecting a widening gap between inpatient income and expenditure.

4. **Concentration of financial losses across departments:** General Medicine, Mental Health and Respiratory accounted for a combined deficit of approximately £5.1 million in 2025. This represents nearly the entire Trust's inpatient deficit, highlighting the concentration of financial pressures within these three departments.

5. **Increase in 30-day readmissions:** The Trust's 30-day readmission rate increased from 6.5% in 2024 to 7.1% in 2025. Respiratory and General Medicine recorded rates of 10.6% and 8.7%, respectively, both exceeding the upper control limit of the funnel plot. This suggests that the higher readmission rates observed in these departments warrant further investigation.

6. **Persistent inequalities in outpatient attendance:** In 2025, patients from the most deprived areas (IMD deciles 1–3) recorded a Did Not Attend (DNA) rate of 13.6%, compared with 7.6% among patients from the least deprived areas (IMD deciles 8–10). The gap of approximately 6 percentage points remained relatively unchanged throughout the four-year period, ranging between 5.8 and 6.3 percentage points.

7. **Workforce stability and reliance on agency staff:** The vacancy rate declined from 12.3% in 2022 to 8.7% in 2025, while sickness absence and staff turnover stood at 4.6% and 14.1%, respectively, in 2025. A positive correlation of 0.61 between vacancy rates and agency expenditure across ten departments indicates that departments with higher vacancy rates generally incurred greater agency staffing costs.

8. **Increasing demand for emergency care:** A&E attendances increased consistently over the observed period, rising from 21,000 in 2022 to 24,318 in 2025, representing an overall increase of approximately 15.8%. The proportion of patients leaving without being seen also reached its highest level in 2025, at 5.37%.

9. **Limitations of the reported 18-week RTT performance:** The reported 18-week Referral to Treatment (RTT) performance of 74.2% in 2025 should be interpreted with caution. Calculating performance by referral year excludes patients whose treatment pathways remain incomplete, potentially overstating performance for the most recent year. When calculated by the year in which treatment commenced, performance stood at 61.3%, below the 65% interim target.

10. **Consistent winter pressures across hospital operations:** A recurring seasonal pattern was identified across urgent and emergency care, bed capacity, workforce and inpatient activity. 

The winter months consistently recorded lower A&E 4-hour performance, higher bed occupancy, increased sickness absence and greater inpatient admissions. In January 2025, the Trust recorded 1,608 admissions compared with 1,107 in July, while A&E 4-hour performance stood at 49.2% and 63.0%, respectively. These findings highlight the extent to which operational pressures coincide during the winter period.


## Why the margin is falling

| Year | Income (£M) | Cost (£M) | Surplus/deficit (£M) | Margin | Income per stay | Cost per stay | Cost per £1 of income |
|---|---|---|---|---|---|---|---|
| 2022 | 47.39 | 49.89 | -2.50 | -5.3% | £3,703 | £3,898 | £1.05 |
| 2023 | 52.44 | 55.88 | -3.44 | -6.6% | £3,709 | £3,952 | £1.07 |
| 2024 | 56.07 | 60.83 | -4.76 | -8.5% | £3,689 | £4,002 | £1.08 |
| 2025 | 56.28 | 61.63 | -5.35 | -9.5% | £3,645 | £3,991 | £1.10 |

Between 2022 and 2025, inpatient income increased by 18.8%, while expenditure grew by 23.5%. Over the same period, average income per inpatient stay declined by 1.6%, while the average cost per stay increased by 2.4%. Consequently, the deficit per inpatient stay widened from £195 to £346, while the cost per bed day increased from £952 to £1,016.

Further analysis was carried out to determine whether the decline in financial performance was driven by rising costs within individual departments or a shift in activity towards departments operating at a loss. To assess this, inpatient expenditure for 2025 was recalculated by applying each department's 2022 cost-to-income ratio to its 2025 income. This produced an estimated margin of −5.1%, which was close to the −5.3% recorded in 2022.

Furthermore, the cost incurred for every £1 of income increased across all ten departments. These findings suggest that the deterioration in financial performance was primarily driven by rising costs relative to income within individual departments rather than changes in the distribution of activity across departments.

It is worth noting that the synthetic dataset was designed to reflect an annual increase in costs. The findings therefore demonstrate the effectiveness of the analytical approach in identifying the underlying drivers of financial deterioration and should not be interpreted as evidence of cost trends within an actual hospital trust.

2025 margin by department:

| Department | Margin | Surplus/deficit (£M) |
|---|---|---|
| Orthopaedics | +7.3% | +0.5 |
| General Surgery | +3.8% | +0.3 |
| Oncology | -2.9% | -0.2 |
| Cardiology | -4.1% | -0.2 |
| Maternity | -6.0% | -0.2 |
| Paediatrics | -9.0% | -0.2 |
| Emergency Medicine | -12.8% | -0.3 |
| Respiratory | -20.6% | -1.0 |
| Mental Health | -21.4% | -1.7 |
| General Medicine | -23.8% | -2.4 |

## What drives each outcome in 2025

Analysing each year independently removes the influence of year-on-year trends, allowing the analysis to focus on variations within the selected year.

| Outcome | Moves it most | Barely moves it |
|---|---|---|
| 4-hour performance | Month (47.7% to 64.7%), triage category (47.8% to 95.2%) | Arrival mode, day of week |
| Bed occupancy | Month (74.4% to 99.3%) | Department (84.0% to 86.0%) |
| Length of stay | Department (1.1 to 11.6 days) | Not tested |
| Readmission | Department (5.3% to 10.6%), age band (6.1% to 11.8%) | Diagnosis group |
| Mortality | Age band (1.15% to 4.98%) | Not tested |
| DNA rate | Deprivation, and Mental Health specialty (14.0%) | Other specialties |
| Margin | Department, admission type (emergency -16.2%, elective +0.4%), stay length (same-day +6.4%, 8+ days -31.8%) | Not tested |
| Satisfaction | Whether the patient was readmitted (3.67 against 4.04) | Department |
| Staff incidents | Nothing found | All factors tested |

In 2025, only 34.0% of inpatient stays generated income in excess of their associated costs.

## Recommendations

| Recommendation | Priority | Measure to track |
|---|---|---|
| Increase staffing levels and bed capacity during the winter months of December to February | High | 4-hour %, days above 92%, LWBS % |
| Review discharge planning and post-discharge care in General Medicine and Respiratory to address high readmission rates | High | Readmission rate, funnel Z |
| Review the cost of stays in General Medicine, Mental Health and Respiratory | High | Inpatient margin %, cost per bed day |
| Reduce delayed discharges in Cardiology, General Medicine, Respiratory and Mental Health, where rates are approximately 1.9%, compared with 0.4% – 0.5% in other departments. | Medium | Delayed discharge rate |
| Introduce targeted appointment reminders and flexible booking options for patients from the most deprived areas (IMD deciles 1–3) | Medium | DNA gap (pts) |
| Prioritise recruitment in Paediatrics and Oncology, where vacancy rates stand at 11.3% and 10.6%, respectively, to reduce reliance on agency staff | Medium | Vacancy rate, agency spend % of pay |
| Improve patient participation in satisfaction surveys to increase the response rate beyond the current level of approximately 30% | Low | Response rate % |

## Data and Analytical Limitations

The following limitations should be considered when interpreting the findings presented in this report:

- Synthetic data: The dataset was generated for analytical purposes and does not fully reflect the complexities of actual hospital operations. Several variables were generated independently, resulting in limited meaningful variation across diagnosis groups, staff incidents, arrival modes, days of the week and departmental bed occupancy..
- Patient demographics: Patient age was generated independently of department, resulting in unrealistic demographic distributions. For example, approximately 22% of Maternity admissions involve patients aged 65 or over.
- Financial coverage: The financial analysis is limited to inpatient activity and does not represent the Trust's overall financial position. Agency staffing expenditure was calculated using an assumed hourly rate of £45.
- A&E reporting: Urgent and emergency care performance is reported at Trust level, with no departmental breakdown.
- Bed occupancy and admissions: The bed occupancy and admissions datasets were generated independently. As a result, the number of bed days calculated from inpatient stays does not reconcile with the recorded number of occupied beds.
- 12-hour breaches: Breaches are measured from the patient's arrival in A&E rather than from the decision to admit, as the latter is not captured in the dataset.
- Satisfaction results with fewer than 30 responses are hidden.
- Reporting period: The admissions dataset ends on 31 December 2025. Outcomes requiring a follow-up period beyond this date may therefore be slightly understated for 2025.

Next Steps

- Further analysis should focus on the following areas:

- Extend the single-year analysis to 2023 and 2024 to establish whether the patterns identified in 2025 are consistent across earlier years.

- Validate the findings on inpatient financial performance using actual hospital costing data.

- Link A&E attendances to admitting departments to enable departmental analysis of emergency care activity.

- Use actual agency staffing rates to improve the accuracy of workforce expenditure calculations.

- Reconcile bed occupancy records with inpatient admissions to ensure consistency between the two datasets.

## Validation

To verify the accuracy of the Power BI measures, each headline figure for 2025 was independently recalculated from the source CSV files using T-SQL. The SQL queries used for this exercise are documented in Appendix B of the report. The recalculated figures serve as reference values against which the corresponding Power BI measures can be checked to identify any discrepancies in the calculations.

| Measure | Selection | Reference value |
|---|---|---|
| 4-Hour Performance % | 2025 | 56.9% |
| Bed Occupancy % | 2025 | 85.1% |
| Avg Length of Stay | 2025 | 3.93 days |
| DNA Rate % | 2025 | 9.3% |
| 30-Day Readmission Rate % | 2025 | 7.12% |
| Inpatient Margin % | 2025 | -9.5% |
| Vacancy Rate % | 2025 | 8.7% |
| Sickness mean | All 48 months | 4.70% |

Methodological Notes:

- Sickness control limits are the mean plus and minus two standard deviations of 48 monthly FTE-weighted rates (3.51% to 5.89%).
- Each department's 30-day readmission rate is compared with the overall Trust rate, taking into account the number of admissions recorded by the department. A Z-score above 1.96 indicates performance outside the upper 95% control limit, while a score above 3.09 indicates performance outside the upper 99.8% control limit.
- Bed occupancy is classified into three bands: safe (85% or below), watch (above 85% and up to 92%) and unsafe (above 92%). These thresholds are used as operational reference points rather than formal NHS standards..
- For this analysis, bed turnover is calculated by dividing total inpatient admissions by the total available bed-days within the selected reporting period. This provides an indication of inpatient activity relative to available bed capacity.

## Glossary

| Term | Meaning |
|---|---|
| A&E | Accident and emergency department |
| ALOS | Average length of stay, in days |
| DNA | Did not attend: a patient missed an appointment |
| FTE | Full-time equivalent: staffing in units of one full-time worker |
| IMD | Index of Multiple Deprivation. Decile 1 is the most deprived 10% of areas |
| LWBS | Left without being seen |
| Percentage points | The plain difference between two percentages |
| RTT | Referral to treatment: time from referral to the start of treatment |
| SPC | Statistical process control: a chart with an average and control limits |
