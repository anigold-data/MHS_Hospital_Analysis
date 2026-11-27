# Measures

All 250 measures in the Power BI model, taken from the measures export and grouped by the table each one sits in. DAX is shown on one line.

## Contents

- [A&E](#ae) (15)
- [Admissions, outcomes and satisfaction](#admissions-outcomes-and-satisfaction) (32)
- [Beds](#beds) (13)
- [Referral to treatment](#referral-to-treatment) (8)
- [Outpatients and DNA](#outpatients-and-dna) (18)
- [Workforce](#workforce) (18)
- [Finance](#finance) (14)
- [Time intelligence](#time-intelligence) (16)
- [Targets, thresholds and RAG status](#targets-thresholds-and-rag-status) (20)
- [Scorecard](#scorecard) (6)
- [Colour measures (conditional formatting)](#colour-measures-conditional-formatting) (40)
- [Card notes and reference labels](#card-notes-and-reference-labels) (35)
- [Visual titles](#visual-titles) (4)
- [Page headers and footnotes](#page-headers-and-footnotes) (11)
- [Things to fix](#things-to-fix)

## A&E

| Measure | DAX | Format |
|---|---|---|
| Total A&E Attendances | `DISTINCTCOUNT(fact_ae_attendances[AttendanceID])` | 0 |
| 4-Hour Compliant Attendances | `CALCULATE([Total A&E Attendances], fact_ae_attendances[TotalMinsInAE] <= 240)` | 0 |
| 4-Hour Performance % | `DIVIDE([4-Hour Compliant Attendances], [Total A&E Attendances], 0)` | 0.00% |
| Average Minutes to Triage | `AVERAGE(fact_ae_attendances[MinsToTriage])` | 0.00 |
| Avg. Mins to Doctor | `AVERAGE(fact_ae_attendances[MinsToDoctor])` | 0.00 |
| Average Total Minutes in A&E | `AVERAGE(fact_ae_attendances[TotalMinsInAE])` |  |
| 12-Hour Breaches | `CALCULATE([Total A&E Attendances], fact_ae_attendances[TotalMinsInAE] > 720)` | 0 |
| LWBS Count | `CALCULATE([Total A&E Attendances], fact_ae_attendances[Outcome] = "Left Without Being Seen")` | 0 |
| LWBS % | `DIVIDE([LWBS Count], [Total A&E Attendances])` | 0.00% |
| A&E Admission Conversion % | `DIVIDE(CALCULATE([Total A&E Attendances], fact_ae_attendances[Outcome] = "Admitted"), [Total A&E Attendances], 0)` | 0.00% |
| Ambulance Arrival % | `DIVIDE(CALCULATE([Total A&E Attendances], fact_ae_attendances[ArrivalMode] = "Amubulance"), [Total A&E Attendances], 0)` | 0.00% |
| A&E Attendances YoY Rate | `VAR CurrentYear = [Total A&E Attendances] VAR LastYear = CALCULATE([Total A&E Attendances], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(CurrentYear), DIVIDE(CurrentYear - LastYear, LastYear, BLANK()))` | 0.00% |
| Critical 12-Hour Breaches | `CALCULATE([Total A&E Attendances], fact_ae_attendances[TriageCategory] = "2" && fact_ae_attendances[TotalMinsInAE] >= 720)` | 0 |
| 12-Hour Breaches YoY | `VAR CurrentYear = [12-Hour Breaches] VAR LastYear = CALCULATE([12-Hour Breaches], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(CurrentYear), DIVIDE(CurrentYear - LastYear, LastYear, BLANK()))` |  |
| Avg Mins to Doc YOY Variance | `VAR LastYear = CALCULATE([Avg. Mins to Doctor],SAMEPERIODLASTYEAR(dim_date[Date])) VAR CurrentYear = [Avg. Mins to Doctor] RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), DIVIDE(CurrentYear - LastYear, LastYear))` |  |

## Admissions, outcomes and satisfaction

| Measure | DAX | Format |
|---|---|---|
| Total Admissions | `DISTINCTCOUNT(fact_admissions[AdmissionID])` | #,0 |
| Emergency Admissions | `CALCULATE([Total Admissions], fact_admissions[AdmissionType] = "Emergency")` | 0 |
| Elective Admissions | `CALCULATE([Total Admissions], fact_admissions[AdmissionType] = "Elective")` | 0 |
| Emergency Admission % | `IF(ISBLANK([Emergency Admissions]) && ISBLANK([Total Admissions]), BLANK(), DIVIDE([Emergency Admissions], [Total Admissions], 0))` | 0.0% |
| Total Bed Days | `SUM(fact_admissions[LengthOfStayDays])` | 0 |
| Avg Length of Stay(Days) | `DIVIDE([Total Bed Days], [Total Admissions], 0)` | 0.00 |
| Long-Stay Patients (7+ days) | `CALCULATE([Total Admissions], fact_admissions[LengthOfStayDays] >= 7)` | 0 |
| Same-Day Discharge % | `DIVIDE(CALCULATE([Total Admissions], fact_admissions[LengthOfStayDays] = 0), [Total Admissions], 0)` | 0.00% |
| Discharges | `CALCULATE([Total Admissions], USERELATIONSHIP(dim_date[DateKey], fact_admissions[DischargeDateKey]))` | 0 |
| Deaths | `SUM(fact_admissions[Died])` | 0 |
| Readmissions | `SUM(fact_admissions[Readmitted30Days])` | 0 |
| 30-Day Readmission Rate % | `DIVIDE([Readmissions], [Total Admissions], 0)` | 0.00% |
| Mortality Rate % | `DIVIDE([Deaths], [Total Admissions], 0)` | 0.00% |
| Unique Patients | `DISTINCTCOUNT(fact_admissions[PatientID])` | 0 |
| Admissions YOY Variance | `VAR LastYear = CALCULATE([Total Admissions],SAMEPERIODLASTYEAR(dim_date[Date])) VAR CurrentYear = [Total Admissions] RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), DIVIDE(CurrentYear - LastYear, LastYear))` | 0.00% |
| Maternity Admissions | `CALCULATE([Total Admissions], fact_admissions[AdmissionType] = "Maternity")` | 0 |
| Satisfaction Responses | `COUNT(fact_admissions[PatientSatisfaction_1to5])` | 0 |
| Response Rate % | `DIVIDE([Satisfaction Responses], COUNTROWS(fact_admissions))` | 0.00% |
| % Satisfied (4-5) | `VAR Responses = [Satisfaction Responses] VAR Satisfied = [Satisfied 4-5] RETURN IF(Responses >= 30, DIVIDE(Satisfied, Responses))` | 0.00% |
| Readmission Trust Rate | `CALCULATE([30-Day Readmission Rate %], REMOVEFILTERS(dim_department))` |  |
| Readmission Funnel Z | `VAR p = [Readmission Trust Rate] VAR n = [Total Admissions] VAR se = IF(n > 0, SQRT(DIVIDE(p * (1 - p), n))) RETURN IF(se > 0, DIVIDE([30-Day Readmission Rate %] - p, se))` |  |
| Readmission Mean | `CALCULATE([30-Day Readmission Rate %], REMOVEFILTERS(dim_date))` | 0.00% |
| Readmission Upper Limit | `VAR p = [Readmission Mean] VAR n = [Total Admissions] RETURN IF(n > 0, MIN(1, p + 3 * SQRT(DIVIDE(p * (1 - p), n))))` | 0.00% |
| Readmission Lower Limit | `VAR p = [Readmission Mean] VAR n = [Total Admissions] RETURN IF(n > 0, MAX(0, p - 3 * SQRT(DIVIDE(p * (1 - p), n))))` | 0.00% |
| Avg Satisfaction | `IF([Satisfaction Responses] >= 30, AVERAGE(fact_admissions[PatientSatisfaction_1to5]))` | 0.0 |
| Satisfaction YoY (score) | `VAR CurrentValue = [Avg Satisfaction] VAR PriorValue = CALCULATE([Avg Satisfaction], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentValue) && NOT ISBLANK(PriorValue), CurrentValue - PriorValue)` |  |
| Emergency Admission YOY Variance | `VAR CurrentYear = [Emergency Admission %] VAR LastYear = CALCULATE([Emergency Admission %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), (CurrentYear - LastYear) * 100)` |  |
| Avg Length of Stay YOY Variance | `VAR LastYear = CALCULATE([Avg Length of Stay(Days)],SAMEPERIODLASTYEAR(dim_date[Date])) VAR CurrentYear = [Avg Length of Stay(Days)] RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), DIVIDE(CurrentYear - LastYear, LastYear))` |  |
| % Satisfied YOY pp | `VAR CurrentValue = [% Satisfied (4-5)] VAR PriorValue = CALCULATE([% Satisfied (4-5)], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentValue) && NOT ISBLANK(PriorValue), (CurrentValue - PriorValue) * 100)` |  |
| Satisfied 4-5 | `CALCULATE(COUNTROWS(fact_admissions), fact_admissions[PatientSatisfaction_1to5] >= 4)` | 0 |
| Mortality Rate YOY pp | `VAR CurrentValue = [Mortality Rate %] VAR PriorValue = CALCULATE([Mortality Rate %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentValue) && NOT ISBLANK(PriorValue), (CurrentValue - PriorValue) * 100)` |  |
| Readmission Rate YOY pp | `VAR CurrentValue = [30-Day Readmission Rate %] VAR PriorValue = CALCULATE([30-Day Readmission Rate %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentValue) && NOT ISBLANK(PriorValue), (CurrentValue - PriorValue) * 100)` |  |

## Beds

| Measure | DAX | Format |
|---|---|---|
| Available Beds | `SUM(fact_bed_occupancy[AvailableBeds])` | 0 |
| Occupied Beds | `SUM(fact_bed_occupancy[OccupiedBeds])` | #,0 |
| Bed Occupancy % | `DIVIDE([Occupied Beds], [Available Beds], 0)` | 0.00% |
| Delayed Discharge Bed | `SUM(fact_bed_occupancy[DelayedDischarges])` | 0 |
| Delayed Discharge Rate % | `DIVIDE([Delayed Discharge Bed], [Occupied Beds], 0)` | 0.00% |
| Days Above 92% Occupancy | `COUNTROWS(FILTER(VALUES(dim_date), [Bed Occupancy %] > 0.92))` | 0 |
| Bed Turnover Rate | `DIVIDE([Total Admissions], [Available Beds], 0)` | 0.0% |
| Bed Occupancy Variance Year(pp) | `VAR CurrentYear = [Bed Occupancy %] VAR LastYear = CALCULATE([Bed Occupancy %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), (CurrentYear - LastYear) * 100)` | 0.00% |
| Days above 92% YOY Variance | `VAR LastYear = CALCULATE([Days Above 92% Occupancy],SAMEPERIODLASTYEAR(dim_date[Date])) VAR CurrentYear = [Days Above 92% Occupancy] RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), DIVIDE(CurrentYear - LastYear, LastYear))` |  |
| Bed Turnover Rate Variance YoY(pp) | `VAR CurrentYear = [Bed Turnover Rate] VAR LastYear = CALCULATE([Bed Turnover Rate], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), (CurrentYear - LastYear) * 100)` |  |
| Days Safe | `COUNTROWS(FILTER(VALUES(dim_date[Date]), VAR Occ = [Bed Occupancy %] RETURN NOT ISBLANK(Occ) && Occ <= [OccupancySafeLevel]))` | 0 |
| Days Watch | `COUNTROWS(FILTER(VALUES(dim_date[Date]), VAR Occ = [Bed Occupancy %] RETURN NOT ISBLANK(Occ) && Occ > [OccupancySafeLevel] && Occ <= [OccupancyThreshold]))` | 0 |
| Days Unsafe | `COUNTROWS(FILTER(VALUES(dim_date[Date]), VAR Occ = [Bed Occupancy %] RETURN NOT ISBLANK(Occ) && Occ > [OccupancyThreshold]))` | 0 |

## Referral to treatment

| Measure | DAX | Format |
|---|---|---|
| Total Pathways | `DISTINCTCOUNT(fact_rtt_referrals[PathwayID])` | 0 |
| Completed Pathways | `CALCULATE([Total Pathways], fact_rtt_referrals[Status] = "Completed")` | 0 |
| Waiting List Size | `CALCULATE([Total Pathways], fact_rtt_referrals[Status] = "Still Waiting")` | 0 |
| Completed Within 18 Weeks | `CALCULATE([Completed Pathways], fact_rtt_referrals[WeeksWaiting] <= 18)` | 0 |
| 18-Week RTT % | `DIVIDE([Completed Within 18 Weeks], [Completed Pathways], 0)` | 0.00% |
| Avg Weeks Waiting | `AVERAGE(fact_rtt_referrals[WeeksWaiting])` |  |
| Median Weeks Waiting | `MEDIAN(fact_rtt_referrals[WeeksWaiting])` |  |
| 52-Week Breaches | `CALCULATE(COUNTROWS(FILTER(fact_rtt_referrals, fact_rtt_referrals[WeeksWaiting] > 52)), fact_rtt_referrals[Status] = "Still Waiting")` | 0 |

## Outpatients and DNA

| Measure | DAX | Format |
|---|---|---|
| Total Appointments | `DISTINCTCOUNT(fact_outpatient[AppointmentID])` | 0 |
| Attended Appointments | `CALCULATE([Total Appointments], fact_outpatient[Status] = "Attended")` | 0 |
| DNA(Did Not Attend) Count | `CALCULATE([Total Appointments], fact_outpatient[Status] = "DNA")` | 0 |
| DNA Rate % | `DIVIDE([DNA(Did Not Attend) Count], [Total Appointments], 0)` | 0.00% |
| Cancellation Rate % | `DIVIDE(CALCULATE([Total Appointments], fact_rtt_referrals[Status] = "Cancelled"), [Total Appointments], 0)` |  |
| Attendance Rate % | `DIVIDE([Attended Appointments], [Total Appointments], 0)` |  |
| Wasted Slots | `[DNA(Did Not Attend) Count] + CALCULATE([Total Appointments], fact_outpatient[Status] = "Cancelled")` | 0 |
| Avg Wait to Appointment (Days) | `AVERAGE(fact_outpatient[WaitDays])` |  |
| First-to-Follow-Up Ratio | `DIVIDE(CALCULATE([Total Appointments], fact_outpatient[AppointmentType] = "Follow-up"), CALCULATE([Total Appointments], fact_outpatient[AppointmentType] = "First"), 0)` | 0.00 |
| DNA Gap (pts) | `VAR MostDeprivedRate = [Most Deprived Rate] VAR LeastDeprivedRate = [Least Deprived Rate] VAR GapPoints = (MostDeprivedRate - LeastDeprivedRate) * 100 RETURN GapPoints` |  |
| DNA Gap Ratio | `VAR MostDeprivedRate = [Most Deprived Rate] VAR LeastDeprivedRate = [Least Deprived Rate] VAR DNAGapRatio = FORMAT(DIVIDE(MostDeprivedRate, LeastDeprivedRate), "0.0""x""") RETURN DNAGapRatio` |  |
| Most Deprived Rate | `CALCULATE([DNA Rate %], dim_patient[IMDDecile] <= 3)` |  |
| Least Deprived Rate | `CALCULATE([DNA Rate %], dim_patient[IMDDecile] >= 8)` |  |
| DNA YOY Change(pp) | `VAR CurrentYear = [DNA Rate %] VAR LastYear = CALCULATE([DNA Rate %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF(NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), CurrentYear - LastYear)` | 0.00% |
| DNA Rate Trust | `CALCULATE([DNA Rate %], REMOVEFILTERS(dim_patient))` | 0.00% |
| DNA Rate YOY pp | `VAR CurrentValue = [DNA Rate %] VAR PriorValue = CALCULATE([DNA Rate %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentValue) && NOT ISBLANK(PriorValue), (CurrentValue - PriorValue) * 100)` |  |
| DNA Gap YOY pts | `VAR CurrentValue = [DNA Gap (pts)] VAR PriorValue = CALCULATE([DNA Gap (pts)], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentValue) && NOT ISBLANK(PriorValue), CurrentValue - PriorValue)` |  |
| Response Rate YOY pp | `VAR CurrentValue = [Response Rate %] VAR PriorValue = CALCULATE([Response Rate %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentValue) && NOT ISBLANK(PriorValue), (CurrentValue - PriorValue) * 100)` |  |

## Workforce

| Measure | DAX | Format |
|---|---|---|
| Budgeted FTE | `AVERAGEX(VALUES(dim_date[MonthStart]), CALCULATE(SUM(fact_staffing[BudgetedFTE])))` |  |
| Actual FTE | `AVERAGEX(VALUES(dim_date[MonthStart]), CALCULATE(SUM(fact_staffing[ActualFTE])))` |  |
| Vacancy Rate % | `DIVIDE(([Budgeted FTE] - [Actual FTE]), [Budgeted FTE], 0)` | 0.00% |
| Agency Hours | `SUM(fact_staffing[AgencyHours])` | 0 |
| Staff Turnover % | `VAR LeaversFTE = SUM(fact_staffing[LeaversFTE]) VAR MonthsinPeriod = DISTINCTCOUNT(fact_staffing[MonthStart]) VAR StaffTurnoverRate = DIVIDE(LeaversFTE, [Actual FTE]) * DIVIDE(12, MonthsinPeriod) RETURN StaffTurnoverRate` | #,0.00% |
| Admissions per FTE | `DIVIDE([Total Admissions], [Actual FTE], 0)` |  |
| Training Non-Compliant Staff | `SUM(fact_staffing[TrainingNonCompliantStaff])` | 0 |
| Staff Incidents | `SUM(fact_staffing[StaffIncidents])` | 0 |
| Avg Sickness Rate % | `DIVIDE(SUMX(fact_staffing, fact_staffing[SicknessRatePct] * fact_staffing[ActualFTE]), SUM(fact_staffing[ActualFTE]))` |  |
| Vacancy Rate YOY pts | `VAR CurrentYear = [Vacancy Rate %] VAR LastYear = CALCULATE([Vacancy Rate %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), (CurrentYear - LastYear) * 100)` | 0.0 |
| Staff Turnover Rate YOY Variance | `VAR CurrentYear = [Staff Turnover %] VAR LastYear = CALCULATE([Staff Turnover %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), (CurrentYear - LastYear) * 100)` |  |
| Avg Sickness Rate YOY pts | `VAR CurrentValue = [Avg Sickness Rate %] VAR PriorValue = CALCULATE([Avg Sickness Rate %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentValue) && NOT ISBLANK(PriorValue), CurrentValue - PriorValue)` |  |
| Sickness Mean | `AVERAGEX(CALCULATETABLE(VALUES(dim_date[MonthStart]), REMOVEFILTERS(dim_date)), [Sickness Monthly Rate])` | 0.00 |
| Sickness Std Dev | `STDEVX.P(CALCULATETABLE(VALUES(dim_date[MonthStart]), REMOVEFILTERS(dim_date)), [Sickness Monthly Rate])` | 0.00 |
| Sickness Upper Limit | `[Sickness Mean] + 2 * [Sickness Std Dev]` | 0.00 |
| Sickness Lower Limit | `[Sickness Mean] - 2 * [Sickness Std Dev]` | 0.00 |
| Staff Incidents YOY Variance | `VAR LastYear = CALCULATE([Staff Incidents],SAMEPERIODLASTYEAR(dim_date[Date])) VAR CurrentYear = [Staff Incidents] RETURN IF([Period Comparable] && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), DIVIDE(CurrentYear - LastYear, LastYear))` |  |
| Sickness Monthly Rate | `CALCULATE([Avg Sickness Rate %], ALLEXCEPT(dim_date, dim_date[MonthStart]))` |  |

## Finance

| Measure | DAX | Format |
|---|---|---|
| Total Income | `SUM(fact_admissions[Income_GBP])` | £#,0.00 |
| Total Cost | `SUM(fact_admissions[Cost_GBP])` | £#,0.00 |
| Surplus / Deficit | `[Total Income] - [Total Cost]` | £#,0.00 |
| Inpatient Margin % | `DIVIDE([Surplus / Deficit], [Total Income], 0)` | 0.00% |
| Cost per Bed Day | `DIVIDE([Total Cost], [Total Bed Days], 0)` | £#,0.00 |
| Cost per Admission | `DIVIDE([Total Cost], [Total Admissions])` | 0.00 |
| Income per Admission | `DIVIDE([Total Income], [Total Admissions])` | £#,0.00 |
| Non-Pay Cost | `[Total Cost] - [Pay Cost]` |  |
| Pay Cost | `SUM(fact_staffing[StaffCost_GBP])` | £#,0 |
| Pay Cost % of Total Cost | `CALCULATE(DIVIDE([Pay Cost], [Total Cost]), KEEPFILTERS(dim_department[DepartmentID] <> 1))` |  |
| Surplus/Deficit Variance % | `VAR CurrentYear = [Surplus / Deficit] VAR LastYear = CALCULATE([Surplus / Deficit], SAMEPERIODLASTYEAR(dim_date[Date])) VAR MonthsNow = DISTINCTCOUNT(dim_date[MonthStart]) VAR MonthsLast = CALCULATE(DISTINCTCOUNT(dim_date[MonthStart]), SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF(MonthsNow = MonthsLast && NOT ISBLANK(CurrentYear) && NOT ISBLANK(LastYear), DIVIDE(CurrentYear - LastYear, ABS(LastYear)))` | #,0.00% |
| Agency Spend | `SUM(fact_staffing[AgencyHours]) * [Agency Hourly Rate]` | 0 |
| Agency Spend % of Pay | `DIVIDE([Agency Spend], [Pay Cost])` | 0.00% |
| InPatient Income Margin Rate YOY pts | `VAR CurrentValue = [Avg Sickness Rate %] VAR PriorValue = CALCULATE([Avg Sickness Rate %], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN IF([Period Comparable] && NOT ISBLANK(CurrentValue) && NOT ISBLANK(PriorValue), CurrentValue - PriorValue)` |  |

## Time intelligence

| Measure | DAX | Format |
|---|---|---|
| Admissions YTD | `CALCULATE([Total Admissions], DATESYTD(dim_date[Date]))` | 0 |
| Deaths YTD | `CALCULATE([Deaths], DATESYTD(dim_date[Date]))` | 0 |
| Admissions FYTD | `CALCULATE([Total Admissions], DATESYTD(dim_date[Date], "3-31"))` | 0 |
| Admissions YOY % | `VAR CurrentYear = [Total Admissions] VAR LastYear = CALCULATE([Total Admissions], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN DIVIDE(CurrentYear - LastYear, LastYear)` |  |
| Admissions MOM % | `VAR CurrentMonth = [Total Admissions] VAR LastMonth = CALCULATE([Total Admissions], DATEADD(dim_date[Date], -1, MONTH)) RETURN DIVIDE(CurrentMonth - LastMonth, LastMonth)` | 0.00% |
| Admissions 3M Rolling Avg | `VAR Window = DATESINPERIOD(dim_date[Date], MAX(dim_date[Date]), -3, MONTH) RETURN CALCULATE(AVERAGEX(VALUES(dim_date[MonthStart]), [Total Admissions]), Window)` |  |
| Income YTD | `CALCULATE([Total Income], DATESYTD(dim_date[Date]))` |  |
| Income FYTD | `CALCULATE([Total Income], DATESYTD(dim_date[Date], "3-31"))` |  |
| Income YOY % | `VAR CurrentIncome = [Total Income] VAR LastYear = CALCULATE([Total Income], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN DIVIDE(CurrentIncome - LastYear, LastYear)` | 0.00% |
| Income 3M Rolling Avg | `VAR window = DATESINPERIOD(dim_date[Date], MAX(dim_date[Date]), -3, MONTH) RETURN CALCULATE(AVERAGEX(VALUES(dim_date[MonthStart]), [Total Income]), window)` |  |
| Income MOM % | `VAR CurrentMonth = [Total Income] VAR LastMonth = CALCULATE([Total Income], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN DIVIDE(CurrentMonth - LastMonth, LastMonth)` |  |
| Cost YTD | `CALCULATE([Total Cost], DATESYTD(dim_date[Date]))` |  |
| Cost FYTD | `CALCULATE([Total Cost], DATESYTD(dim_date[Date], "3-31"))` |  |
| Cost 3M Rolling Avg | `VAR window = DATESINPERIOD(dim_date[Date], MAX(dim_date[Date]), -3, MONTH) RETURN CALCULATE(AVERAGEX(VALUES(dim_date[Date]), [Total Cost]), window)` |  |
| Cost MOM % | `VAR CurrentMonth = [Total Cost] VAR LastMonth = CALCULATE([Total Cost], DATEADD(dim_date[Date], -1, MONTH)) RETURN DIVIDE(CurrentMonth - LastMonth, 0)` |  |
| Cost YOY % | `VAR CurrentYear = [Total Cost] VAR LastYear = CALCULATE([Total Cost], SAMEPERIODLASTYEAR(dim_date[Date])) RETURN DIVIDE(CurrentYear - LastYear, LastYear)` |  |

## Targets, thresholds and RAG status

| Measure | DAX | Format |
|---|---|---|
| 4-Hour Variance(pts) | `([4-Hour Performance %] - [4-HourTarget]) * 100` |  |
| RAG 4-Hour | `VAR Target =[4-HourTarget] VAR Actual = [4-Hour Performance %] RETURN IF (ISBLANK(Actual), BLANK(), IF(Actual >= Target, "Green", IF(Actual >= Target - 0.05, "Amber", "Red")))` |  |
| RAG Occupancy | `VAR OccupancyThreshholds = [OccupancyThreshold] VAR OccupancySafeLevels = [OccupancySafeLevel] VAR Actual = [Bed Occupancy %] RETURN IF (ISBLANK(Actual), BLANK(), IF(Actual <= OccupancySafeLevels, "Green", IF(Actual <= OccupancyThreshholds, "Amber", "Red")))` |  |
| RAG RTT | `VAR RTTInterim = [RTTInterimTarget] VAR RTTStandard = [RTTStandardTarget] VAR Actual = [18-Week RTT %] RETURN IF (ISBLANK(Actual), BLANK(), IF(Actual >= RTTStandard, "Green", IF(Actual >= RTTInterim, "Amber", "Red")))` |  |
| 4-HourTarget | `0.78` | 0% |
| OccupancyThreshold | `0.92` | 0.0% |
| OccupancySafeLevel | `0.85` | 0.0% |
| RTTInterimTarget | `0.65` | 0.00% |
| RTTStandardTarget | `0.92` | 0.00 |
| RAG Vacancy YOY Variance | `IF(ISBLANK([Vacancy Rate YOY pts]), BLANK(), IF([Vacancy Rate YOY pts] > 0.00, "Red", IF([Vacancy Rate YOY pts] < 0.00, "Green", "Black")))` |  |
| RG 12-Hour Breach | `IF(ISBLANK([12-Hour Breaches]), BLANK(), IF([12-Hour Breaches] > 0, "Red", IF([12-Hour Breaches] = 0, "Green")))` |  |
| RG 12-Hour YoY Breach | `IF(ISBLANK([12-Hour Breaches YoY]), BLANK(), IF([12-Hour Breaches YoY] > 0, "Red", IF([12-Hour Breaches YoY] <= 0, "Green")))` |  |
| RG Vacancy Rate % | `IF(ISBLANK([Vacancy Rate %]), BLANK(), IF([Vacancy Rate %] > 0.00, "Red", IF([Vacancy Rate %] = 0.00, "Green", "Black")))` |  |
| Period Comparable | `VAR MonthsNow = DISTINCTCOUNT(dim_date[MonthStart]) VAR MonthsLast = CALCULATE(DISTINCTCOUNT(dim_date[MonthStart]), SAMEPERIODLASTYEAR(dim_date[Date])) RETURN DISTINCTCOUNT(dim_date[Year]) = 1 && MonthsNow = MonthsLast && MonthsLast > 0` | TRUE |
| Waterfall Amount | `SWITCH(SELECTEDVALUE('Waterfall Categories'[Category]), "Admission Income", [Total Income], "Pay Cost", -[Pay Cost], "Non-Pay Cost", -[Non-Pay Cost], "Surplus / Deficit", [Surplus / Deficit])` |  |
| Agency Hourly Rate | `45` | 0 |
| Satisfaction Scale Min | `1` | 0 |
| Satisfaction Scale Max | `5` | 0 |
| Satisfaction Target | `4.0` |  |
| 4-HourStandard | `0.95` |  |

## Scorecard

| Measure | DAX | Format |
|---|---|---|
| Agency Hourly Rate Value | `SELECTEDVALUE('Scorecard'[Agency Hourly Rate], 45)` | 0 |
| Scorecard Target | `SWITCH(SELECTEDVALUE('KPI Scorecard'[KPI]), "4-Hour A&E Performance", [4-HourTarget], "Bed Occupancy", [OccupancyThreshold], BLANK())` |  |
| Scorecard Prior | `CALCULATE([Scorecard Actual], SAMEPERIODLASTYEAR(dim_date[Date]))` |  |
| Scorecard Change (pp) | `IF([Period Comparable] && NOT ISBLANK([Scorecard Actual]) && NOT ISBLANK([Scorecard Prior]), ([Scorecard Actual] - [Scorecard Prior]) * 100)` |  |
| Scorecard Status | `VAR KPIs = SELECTEDVALUE('KPI Scorecard'[KPI]) VAR Dir = SELECTEDVALUE('KPI Scorecard'[Direction]) VAR Actual = [Scorecard Actual] VAR Target = [Scorecard Target] VAR Change = [Scorecard Change (pp)] RETURN IF(ISBLANK(Actual), BLANK(), SWITCH(TRUE(), KPIs = "4-Hour A&E Performance", IF(Actual >= Target, "Green", IF(Actual >= Target - 0.05, "Amber", "Red")), KPIs = "Bed Occupancy", IF(Actual <= [OccupancySafeLevel], "Green", IF(Actual <= Target, "Amber", "Red")), ISBLANK(Change), "No comparison", ABS(Change) < 0.2, "Similar", (Dir = "Lower" && Change < 0) \|\| (Dir = "Higher" && Change > 0), "Better", "Worse"))` |  |
| Scorecard Actual | `SWITCH(SELECTEDVALUE('KPI Scorecard'[KPI]), "4-Hour A&E Performance", [4-Hour Performance %], "Bed Occupancy", [Bed Occupancy %], "30-Day Readmission", [30-Day Readmission Rate %], "Mortality", [Mortality Rate %], "DNA Rate", [DNA Rate %], "Vacancy Rate", [Vacancy Rate %], "Inpatient Margin", [Inpatient Margin %])` | 0.0% |

## Colour measures (conditional formatting)

| Measure | DAX | Format |
|---|---|---|
| RAG Color 4-Hour | `SWITCH([RAG 4-Hour], "Green", "#228B22", "Amber", "#FFBF00", "Red", "#D22B2B", BLANK())` |  |
| RAG Color Occupancy | `SWITCH([RAG Occupancy], "Green", "#228B22", "Amber", "#FFBF00", "Red", "#D22B2B", BLANK())` |  |
| RAG Color RTT | `SWITCH([RAG RTT], "Green", "#228B22", "Amber", "#FFBF00", "Red", "#D22B2B", BLANK())` |  |
| RGB Color Vacancy Variance | `SWITCH([RAG Vacancy YOY Variance], "Green", "#228B22", "Red", "#D22B2B", "Black", "#36454F", BLANK())` |  |
| RG Color 12-Hour Breaches | `SWITCH([RG 12-Hour Breach], "Green", "#228B22", "Red", "#D22B2B", BLANK())` |  |
| RG Color 12-Hour YoY Breaches | `SWITCH([RG 12-Hour YoY Breach], "Green", "#228B22", "Red", "#D22B2B", BLANK())` |  |
| RG Color Doctor Waiting Time | `VAR TargetMins = SELECTEDVALUE(dim_triage[TargetTimeMins]) RETURN SWITCH(TRUE(), ISBLANK([Avg. Mins to Doctor]), BLANK(), ISBLANK(TargetMins), BLANK(), [Avg. Mins to Doctor] > TargetMins, "#D22B2B", "#228B22")` |  |
| RAG Triage Colour | `VAR Categories = SELECTEDVALUE(dim_triage[TriageCategory]) RETURN SWITCH(Categories, "1", "#DC2626", "2", "#F59E0B", "3", "#FACC15", "4", "#16A34A", "5", "#3B82F6", "#A1A1AA")` |  |
| RAG Department Colour | `VAR Departments = SELECTEDVALUE(dim_department[DepartmentName]) RETURN SWITCH(Departments, "Emergency Medicine", "#E45756", "General Medicine", "#3478B9", "Cardiology", "#C44569", "Respiratory", "#20A39E", "Orthopaedics", "#8B6BB1", "General Surgery", "#E58E26", "Paediatrics", "#E6B93F", "Maternity", "#D77FA1", "Oncology", "#52796F", "Mental Health", "#6574A8", "#A1A1AA")` |  |
| RGB Color Vacancy Rate | `SWITCH([RG Vacancy Rate %], "Green", "#228B22", "Red", "#D22B2B", "Black", "#36454F", BLANK())` |  |
| RGB Color Staff Turnover | `SWITCH(TRUE(), ISBLANK([Staff Turnover %]), BLANK(), [Staff Turnover %] <= 0.03, "#228B22", [Staff Turnover %] <= 0.05, "#F59E0B", [Staff Turnover %] > 0.05, "#D22B2B", "#36454F")` |  |
| RGB Color Staff YoY Turnover | `VAR Pts = [Staff Turnover Rate YOY Variance] RETURN IF(ISBLANK(Pts), BLANK(), IF(Pts < 0, "#00B050", IF(Pts > 0, "#C00000", "#7F7F7F")))` |  |
| RGB Color Avg Sickness Rate YoY | `SWITCH(TRUE(), ISBLANK([Avg Sickness Rate YOY pts]), BLANK(), [Avg Sickness Rate YOY pts] <= 0.00, "#228B22", [Avg Sickness Rate YOY pts] > 0.00, "#D22B2B", "#36454F")` |  |
| RAG Color Avg Sickness Rate | `SWITCH(TRUE(), ISBLANK([Avg Sickness Rate %]), BLANK(), [Avg Sickness Rate %] <= 0.03, "#228B22", [Avg Sickness Rate %] <= 0.05, "#F59E0B", [Avg Sickness Rate %] > 0.05, "#D22B2B", "#36454F")` |  |
| RG Color Admissions YOY | `VAR Change = [Admissions YOY Variance] RETURN IF(ISBLANK(Change), BLANK(), IF(Change > 0, "#1F3864", IF(Change < 0, "#7F7F7F", "#4A5568")))` |  |
| RGB Color Readmission Funnel | `VAR z = [Readmission Funnel Z] RETURN IF(ISBLANK(z), BLANK(), IF(ABS(z) >= 3.09, "#C00000", IF(ABS(z) >= 1.96, "#FFC000", "#1F3864")))` |  |
| RGC Color Scorecard | `SWITCH([Scorecard Status], "Green", "#00B050", "Better", "#00B050", "Amber", "#FFC000", "Red", "#C00000", "Worse", "#C00000", "Similar", "#7F7F7F", BLANK())` |  |
| RG Color Attendances YOY | `VAR Change = [A&E Attendances YoY Rate] RETURN IF(ISBLANK(Change), BLANK(), IF(Change > 0, "#1F3864", IF(Change < 0, "#7F7F7F", "#4A5568")))` |  |
| RGB Color Avg Mins Doctor Rate YoY | `SWITCH(TRUE(), ISBLANK([Avg Mins to Doc YOY Variance]), BLANK(), [Avg Mins to Doc YOY Variance] <= 0.00, "#228B22", [Avg Mins to Doc YOY Variance] > 0.00, "#D22B2B", "#36454F")` |  |
| RG Color Days Above 92% YOY | `VAR Change = [Days above 92% YOY Variance] RETURN IF(ISBLANK(Change), BLANK(), IF(Change > 0, "#D22B2B", IF(Change < 0,"#228B22", "#7F7F7F")))` |  |
| RG Color Days Above 92% Occupancy | `VAR Change = [Days Above 92% Occupancy] RETURN IF(ISBLANK(Change), BLANK(), IF(Change > 0, "#D22B2B", IF(Change < 0,"#228B22", "#7F7F7F")))` |  |
| RG Color Staff Incidents YoY | `VAR Change = [Staff Incidents YOY Variance] RETURN IF(ISBLANK(Change), BLANK(), IF(Change > 0, "#D22B2B", IF(Change < 0,"#228B22", "#7F7F7F")))` |  |
| RG Color InPatient Income Margin YOY | `VAR Change = [InPatient Income Margin Rate YOY pts] RETURN IF(ISBLANK(Change), BLANK(), IF(Change > 0, "#228B22", IF(Change < 0, "#D22B2B", "#7F7F7F")))` |  |
| RG Color DNA Rate YOY | `VAR Change = [DNA Rate YOY pp] VAR Tolerance = 0.2 RETURN IF(ISBLANK(Change), BLANK(), IF(ABS(Change) < Tolerance, "#7F7F7F", IF(Change > 0, "#D22B2B", "#228B22")))` |  |
| RG Color DNA Gap YOY | `VAR Change = [DNA Gap YOY pts] VAR Tolerance = 0.2 RETURN IF(ISBLANK(Change), BLANK(), IF(ABS(Change) < Tolerance, "#7F7F7F", IF(Change > 0, "#D22B2B", "#228B22")))` |  |
| RG Color Response Rate YOY | `VAR Change = [Response Rate YOY pp] VAR Tolerance = 0.2 RETURN IF(ISBLANK(Change), BLANK(), IF(ABS(Change) < Tolerance, "#7F7F7F", IF(Change > 0, "#228B22", "#D22B2B")))` |  |
| RG Color Satisfied YOY | `VAR Change = [% Satisfied YOY pp] VAR Tolerance = 0.2 RETURN IF(ISBLANK(Change), BLANK(), IF(ABS(Change) < Tolerance, "#7F7F7F", IF(Change > 0, "#228B22", "#D22B2B")))` |  |
| RG Color Mortality YOY | `VAR Change = [Mortality Rate YOY pp] VAR Tolerance = 0.1 RETURN IF(ISBLANK(Change), BLANK(), IF(ABS(Change) < Tolerance, "#7F7F7F", IF(Change > 0, "#D22B2B", "#228B22")))` |  |
| RG Color Readmission YOY | `VAR Change = [Readmission Rate YOY pp] VAR Tolerance = 0.2 RETURN IF(ISBLANK(Change), BLANK(), IF(ABS(Change) < Tolerance, "#7F7F7F", IF(Change > 0, "#D22B2B", "#228B22")))` |  |
| RG Color DNA Rate Callout | `VAR DNARateTarget = 0.08 VAR DNARateAmberLimit = 0.10 VAR V = [DNA Rate %] RETURN IF(ISBLANK(V), BLANK(), IF(V <= DNARateTarget, "#228B22", IF(V <= DNARateAmberLimit, "#C77700", "#D22B2B")))` |  |
| RG Color DNA Gap Callout | `VAR DNAGapTarget = 2 VAR DNAGapAmberLimit = 4 VAR V = [DNA Gap (pts)] RETURN IF(ISBLANK(V), BLANK(), IF(V <= DNAGapTarget, "#228B22", IF(V <= DNAGapAmberLimit, "#C77700", "#D22B2B")))` |  |
| RG Color Response Rate Callout | `VAR ResponseRateTarget = 0.40 VAR ResponseRateAmberLimit = 0.25 VAR V = [Response Rate %] RETURN IF(ISBLANK(V), BLANK(), IF(V >= ResponseRateTarget, "#228B22", IF(V >= ResponseRateAmberLimit, "#C77700", "#D22B2B")))` |  |
| RG Color Satisfied Callout | `VAR SatisfiedTarget = 0.80 VAR SatisfiedAmberLimit = 0.70 VAR V = [% Satisfied (4-5)] RETURN IF(ISBLANK(V), BLANK(), IF(V >= SatisfiedTarget, "#228B22", IF(V >= SatisfiedAmberLimit, "#C77700", "#D22B2B")))` |  |
| RGB Color AgeBand | `SWITCH(SELECTEDVALUE(dim_patient[AgeBand]), "0-17", "#C6DBEF", "18-34", "#9ECAE1", "35-49", "#6BAED6", "50-64", "#3182BD", "65-79", "#08519C", "80+", "#08306B", BLANK())` |  |
| RGB Color IMD Decile | `VAR D = SELECTEDVALUE(dim_patient[IMDDecile]) RETURN IF(ISBLANK(D), BLANK(), IF(D <= 3, "#1F3864", IF(D >= 8, "#2A9D8F", "#8392AB")))` |  |
| RGB Color Diagnosis Readmission | `VAR R = [30-Day Readmission Rate %] VAR T = CALCULATE([30-Day Readmission Rate %], REMOVEFILTERS(fact_admissions[DiagnosisGroup])) RETURN IF(ISBLANK(R), BLANK(), IF(R > T, "#1F3864", "#8392AB"))` |  |
| RG Color Inpatient Margin Callout | `VAR MarginAmberLimit = -0.05 VAR V = [Inpatient Margin %] RETURN IF(ISBLANK(V), BLANK(), IF(V >= 0, "#228B22", IF(V >= MarginAmberLimit, "#C77700", "#D22B2B")))` |  |
| RG Color Surplus Deficit Callout | `VAR M = [Inpatient Margin %] VAR MarginAmberLimit = -0.05 RETURN IF(ISBLANK(M), BLANK(), IF(M >= 0, "#228B22", IF(M >= MarginAmberLimit, "#C77700", "#D22B2B")))` |  |
| RG Color Staff Incidents Callout | `VAR StaffIncidentRate = DIVIDE([Staff Incidents], SUM(fact_staffing[ActualFTE])) * 100 VAR V = StaffIncidentRate VAR StaffIncidentTarget = 1.5 VAR StaffIncidentAmberLimit = 2.0 RETURN IF(ISBLANK(V), BLANK(), IF(V <= StaffIncidentTarget, "#228B22", IF(V <= StaffIncidentAmberLimit, "#C77700", "#D22B2B")))` |  |
| RG Color Emergency Admission % | `VAR Change = [Emergency Admission %] RETURN IF(ISBLANK(Change), BLANK(), IF(Change > 0, "#1F3864", IF(Change < 0, "#7F7F7F", "#4A5568")))` |  |

## Card notes and reference labels

| Measure | DAX | Format |
|---|---|---|
| Note 4-Hour | `IF(ISBLANK([RAG 4-Hour]) \|\| ISBLANK([4-HourTarget]), BLANK(), SWITCH([RAG 4-Hour], "Red", "Below threshold", "Amber", "Below threshold", "Green", "Achieved", BLANK()) & ": vs " & FORMAT([4-HourTarget], "0%") & " target")` |  |
| Note Occupancy | `VAR Stat = SWITCH([RAG Occupancy], "Red", "Above " & FORMAT([OccupancyThreshold], "0%") & " limit", "Amber", "Above " & FORMAT([OccupancySafeLevel], "0%") & " safe level", "Green", "Within safe level", BLANK()) VAR Pp = [Bed Occupancy Variance Year(pp)] VAR Change = IF(ISBLANK(Pp), "select a year to compare", FORMAT(Pp, "+0.0;-0.0;0.0") & " pp vs last year") RETURN IF(ISBLANK(Stat), "No data", [Status Bed Occupancy] & ": " & Change)` |  |
| Note DNA YOY | `VAR Change = ([DNA Rate %] - CALCULATE([DNA Rate %], SAMEPERIODLASTYEAR(dim_date[Date]))) * 100 RETURN IF(ISBLANK(Change), "Select a year to compare", FORMAT(change, "+0.0;-0.0") & "pts vs last year")` |  |
| Note 18-Week RTT | `IF(ISBLANK([RAG RTT]) \|\| ISBLANK([RTTInterimTarget]), BLANK(), SWITCH([RAG RTT], "Red", "Below target", "Amber", "Above target, below standard", "Green", "Standard Achieved", BLANK()) & ": vs " & FORMAT([RTTInterimTarget], "0%") & " Interim target")` |  |
| Status Bed Occupancy | `SWITCH(TRUE(), [Bed Occupancy %] <= 0.85, "Within safe benchmark", [Bed Occupancy %] <= 0.92, "Above safe threshold", "Critical occupancy")` |  |
| Reference Bed Occupancy Target | `"Target: ≤ " & FORMAT([OccupancySafeLevel], "0.0%")` |  |
| Note Occupancy Compare | `FORMAT([Occupied Beds], "#,0") & " out of " & FORMAT([Available Beds], "#,0") & " beds occupied"` |  |
| Reference 4-hour A&E Target | `"Target: >= " & FORMAT([4-HourTarget], "0.0%")` |  |
| Note Vacancy Rate Variance | `VAR Pts = [Vacancy Rate YOY pts] RETURN IF(ISBLANK(Pts), "Select a year to compare", FORMAT(Pts, "+0.0;-0.0;0.0") & " pts vs last year")` |  |
| Note Admissions YOY Rate Variance | `VAR Change = [Admissions YOY Variance] RETURN IF(ISBLANK(Change), "Select a year to compare", FORMAT(Change, "+0.0%;-0.0%;0.0%") & " vs last year")` |  |
| Note A&E YoY Rate Variance | `IF(ISBLANK([A&E Attendances YoY Rate]), "Select a year to compare", FORMAT([A&E Attendances YoY Rate], "+0.00; -0.00; 0.00") & "% vs last year")` |  |
| Note Critical 12-Hour Breaches | `[Critical 12-Hour Breaches] & " Critical Alerts"` |  |
| Note LWBS Compare | `FORMAT([LWBS Count], "#,0") & " out of " & FORMAT([Total A&E Attendances], "#,0") & " were not seen"` |  |
| Note 12-Hour Breach YoY | `IF(ISBLANK([A&E Attendances YoY Rate]), "Select a year to compare", FORMAT([12-Hour Breaches YoY], "+0.00; -0.00; 0.00") & "% vs last year")` |  |
| Note A&E Admission Conversion Compare | `FORMAT(CALCULATE([Total A&E Attendances], fact_ae_attendances[Outcome] = "Admitted"), "#,0") & " out of " & FORMAT([Total A&E Attendances], "#,0") & " were admitted"` |  |
| Note Staff Turnover Rate Variance | `VAR Pts = [Staff Turnover Rate YOY Variance] RETURN IF(ISBLANK(Pts), "Select a year to compare", FORMAT(Pts, "+0.0;-0.0;0.0") & " pts" & IF(Pts < 0, " better", IF(Pts > 0, " worse", "")) & " vs last year")` |  |
| Note Avg Sickness YoY Rate | `VAR Change = [Avg Sickness Rate YOY pts] RETURN IF(ISBLANK(Change), "Select a year to compare", FORMAT(Change, "+0.0;-0.0;0.0") & " pts vs last year")` |  |
| Note Surplus/Deficit YOY Rate | `VAR Change = [Surplus/Deficit Variance %] RETURN IF(ISBLANK(Change), "Select a year to compare", FORMAT(Change, "+0.0%;-0.0%;0.0%") & " vs last year")` |  |
| Satisfaction Gauge Subtitle | `FORMAT([Satisfaction Responses], "#,##0") & " responses \| " & FORMAT([Response Rate %], "0%") & " response rate"` |  |
| Note Satisfaction Gauge | `VAR Score = [Avg Satisfaction] VAR Maximum = [Satisfaction Scale Max] RETURN IF(ISBLANK(Score), BLANK(), FORMAT(Score, "0.0") & " / " & FORMAT(Maximum, "0.0"))` |  |
| Scorecard Subtitle | `VAR Yr = SELECTEDVALUE(dim_date[Year]) VAR Period = IF(ISBLANK(Yr), "All years (2022 to 2025)", "Year " & Yr) VAR Comparison = IF([Period Comparable], "compared with " & (Yr - 1), "no comparison for this selection") RETURN Period & " \| " & Comparison` |  |
| Note Avg. Mins to Doc YoY Rate Variance | `IF(ISBLANK([Avg Mins to Doc YOY Variance]), "Select a year to compare", FORMAT([Avg Mins to Doc YOY Variance], "+0.00; -0.00; 0.00") & "% vs last year")` |  |
| Note Days Above 92% YOY Rate Variance | `VAR Change = [Days above 92% YOY Variance] RETURN IF(ISBLANK(Change), "Select a year to compare", FORMAT(Change, "+0.0%;-0.0%;0.0%") & " vs last year")` |  |
| Note Emergency Admission YoY Variance | `VAR Pts = [Emergency Admission YOY Variance] RETURN IF(ISBLANK(Pts), "Select a year to compare", FORMAT(Pts, "+0.0;-0.0;0.0") & " pts" & " vs last year")` |  |
| Note Avg Length of Stay YoY Variance | `VAR Change = [Avg Length of Stay YOY Variance] RETURN IF(ISBLANK(Change), "Select a year to compare", FORMAT(Change, "+0.0%;-0.0%;0.0%") & " vs last year")` |  |
| Note Bed Turnover YoY Rate | `VAR Pts = [Bed Turnover Rate Variance YoY(pp)] RETURN IF(ISBLANK(Pts), "Select a year to compare", FORMAT(Pts, "+0.0;-0.0;0.0") & " pts vs last year")` |  |
| Note Staff Incidents YOY Rate Variance | `VAR Change = [Staff Incidents YOY Variance] RETURN IF(ISBLANK(Change), "Select a year to compare", FORMAT(Change, "+0.0%;-0.0%;0.0%") & " vs last year")` |  |
| Note InPatient Income Margin YoY Rate | `VAR Change = [InPatient Income Margin Rate YOY pts] RETURN IF(ISBLANK(Change), "Select a year to compare", FORMAT(Change, "+0.0;-0.0;0.0") & " pts vs last year")` |  |
| Note DNA Rate Compare | `VAR Missed = CALCULATE(COUNTROWS(fact_outpatient), fact_outpatient[Status] = "DNA") VAR Booked = COUNTROWS(fact_outpatient) RETURN IF(Booked = 0, "No appointments", FORMAT(Missed, "#,0") & " out of " & FORMAT(Booked, "#,0") & " appointments were missed")` |  |
| Note DNA Gap Compare | `VAR Most = [Most Deprived Rate] VAR Least = [Least Deprived Rate] RETURN IF(ISBLANK(Most) \|\| ISBLANK(Least), "No comparison available", "Most deprived " & FORMAT(Most, "0.0%") & " vs least deprived " & FORMAT(Least, "0.0%"))` |  |
| Note Response Rate Compare | `VAR Answered = [Satisfaction Responses] VAR Admitted = COUNTROWS(fact_admissions) RETURN IF(Admitted = 0, "No admissions", FORMAT(Answered, "#,0") & " out of " & FORMAT(Admitted, "#,0") & " patients answered the survey")` |  |
| Note Satisfied Compare | `VAR Answered = [Satisfaction Responses] VAR Happy = [Satisfied 4-5] RETURN IF(Answered = 0, "No survey responses", FORMAT(Happy, "#,0") & " out of " & FORMAT(Answered, "#,0") & " respondents rated 4 or 5")` |  |
| Note Mortality Compare | `VAR Deaths = SUM(fact_admissions[Died]) VAR Admitted = COUNTROWS(fact_admissions) RETURN IF(Admitted = 0, "No admissions", FORMAT(Deaths, "#,0") & " deaths out of " & FORMAT(Admitted, "#,0") & " admissions")` |  |
| Note Readmission Compare | `VAR Readmitted = SUM(fact_admissions[Readmitted30Days]) VAR Admitted = COUNTROWS(fact_admissions) RETURN IF(Admitted = 0, "No admissions", FORMAT(Readmitted, "#,0") & " readmissions out of " & FORMAT(Admitted, "#,0") & " admissions")` |  |
| Reference 18-Week RTT Target | `"Target: >= " & FORMAT([RTTStandardTarget], "0.0%")` |  |

## Visual titles

| Measure | DAX | Format |
|---|---|---|
| Period Label | `IF(MIN(dim_date[Year]) = MAX(dim_date[Year]), FORMAT(MIN(dim_date[Year]), "0"), FORMAT(MIN(dim_date[Year]), "0") & " to " & FORMAT(MAX(dim_date[Year]), "0"))` |  |
| Title InPatient Income Bridge | `"Inpatient Income to Surplus/Deficit Bridge (£) - " & [Period Label]` |  |
| Title Staff Vacancy Rate | `"Staff Vacancy Rate by Department (% of budgeted FTE) - " & [Period Label]` |  |
| Title Vacancy Rate vs Agency | `"Vacancy Rate vs Agency Spend by Department (% of pay) - " & [Period Label]` |  |

## Page headers and footnotes

| Measure | DAX | Format |
|---|---|---|
| Footnote Performance Summary | `"Synthetic data to " & [Data Up To] & ". " & "Targets: A&E 4-hour " & FORMAT([4-HourTarget], "0%") & " (interim), bed occupancy safe level " & FORMAT([OccupancySafeLevel], "0%") & ", 18-week RTT " & FORMAT([RTTInterimTarget], "0%") & " (interim; standard " & FORMAT([RTTStandardTarget], "0%") & "). " & "Margin covers inpatient activity only; pay cost is part of total cost. Comparisons are with the same period last year."` |  |
| Footnote Urgent Care | `"Synthetic data. A&E is reported trust-wide, not by department. " & "4-hour performance = attendances of 240 minutes or less ÷ all attendances (standard " & FORMAT([4-HourStandard], "0%") & ", interim target " & FORMAT([4-HourTarget], "0%") & "). " & "Left without being seen = patients who left before assessment."` |  |
| Footnote Capacity Flow | `"Synthetic data. Bed occupancy = occupied ÷ available beds; safe level " & FORMAT([OccupancySafeLevel], "0%") & ", limit " & FORMAT([OccupancyThreshold], "0%") & ". Delayed discharge = patients ready to leave ÷ occupied beds. " & "Admissions are included to " & [Data Up To] & "; later discharges are not."` |  |
| Footnote Workforce Finance | `"Synthetic data. FTE is a monthly snapshot (averaged). " & "Pay cost is part of total cost, not additional. Emergency Medicine is excluded from pay-share ratios. " & "Agency spend is estimated at an assumed hourly rate. " & "Finance covers inpatient activity only."` |  |
| Footnote Equity Quality | `"Synthetic data. Mortality and readmission rates are unadjusted for case mix. " & "Satisfaction is voluntary (" & FORMAT([Response Rate %], "0%") & " responded); " & "results from fewer than 30 responses are hidden. " & "DNA gap compares IMD deciles 1 to 3 (most deprived) with 8 to 10. "` |  |
| Data Up To | `FORMAT(CALCULATE(MAX(fact_admissions[AdmissionDate]), ALL(fact_admissions)), "d mmm yyyy")` |  |
| Header Performance Summary | `"Performance Summary \| " & [Period Label]` |  |
| Header Urgent Care | `"Urgent & Emergency Care \| " & [Period Label]` |  |
| Header Capacity Flow | `"Acute Capacity and Flow \| " & [Period Label]` |  |
| Header Workforce Finance | `"Workforce and Finance \| " & [Period Label]` |  |
| Header Equity Quality | `"Equity and Quality \| " & [Period Label]` |  |
