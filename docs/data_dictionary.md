# Data dictionary

This document contains extensive details about the columns in all the 10 CSV tables loaded onto the Power Query interface while analysing the fictional MHS Hospital Performance dataset. The data only covers 1 January 2022 to 31 December 2025.

Dimension tables (`dim_`) here describe things such as patients and departments while the fact tables (`fact_`) record events, and each one links to the dimensions through its ID columns.

| Table | A row represents |
|---|---|
| dim_date | a calendar day |
| dim_department | a department |
| dim_doctor | a doctor |
| dim_patient | a patient |
| fact_admissions | an inpatient stay |
| fact_ae_attendances | an A&E attendance |
| fact_outpatient | an outpatient appointment |
| fact_rtt_referrals | a referral-to-treatment pathway |
| fact_bed_occupancy | a department on one day |
| fact_staffing | a department in one month |

---

## dim_date

| Column | Type | Description |
|---|---|---|
| DateKey | Whole number | Date as yyyymmdd, for example 20250315 |
| Date | Date | Calendar date |
| Year | Whole number | Calendar year |
| Quarter | Text | Q1 to Q4 |
| MonthNum | Whole number | Month number, 1 to 12 |
| MonthName | Text | Month name |
| WeekdayNum | Whole number | 1 = Monday to 7 = Sunday |
| WeekdayName | Text | Day name |
| IsWeekend | 0 or 1 | 1 for Saturday and Sunday |
| FinancialYear | Text | NHS financial year (April to March), for example 2024/25 |

## dim_department

| Column | Type | Description |
|---|---|---|
| DepartmentID | Whole number | Department code, 1 to 10 |
| DepartmentName | Text | Emergency Medicine, General Medicine, Cardiology, Respiratory, Orthopaedics, General Surgery, Paediatrics, Maternity, Oncology, Mental Health |
| AvailableBeds | Whole number | The total number of beds the department has at that moment in time |
| Site | Text | Main Hospital or Community Hospital |

## dim_doctor

| Column | Type | Description |
|---|---|---|
| DoctorID | Whole number | Doctor code |
| DoctorName | Text | Anonymised name stripped of PII, for example Dr 042 |
| DepartmentID | Whole number | Department the doctor works in |
| Grade | Text | Consultant, Registrar or Junior Doctor |

## dim_patient

| Column | Type | Description |
|---|---|---|
| PatientID | Whole number | Patient code |
| Gender | Text | Female or Male |
| Age | Whole number | Age in years |
| AgeBand | Text | 0-17, 18-34, 35-49, 50-64, 65-79 or 80+ |
| IMDDecile | Whole number | Deprivation score of the patient's area, 1 = most deprived to 10 = least deprived |
| PostcodeArea | Text | Postcode area, for example DE1 |

---

## fact_admissions

| Column | Type | Description |
|---|---|---|
| AdmissionID | Whole number | Unique stay code |
| PatientID | Whole number | Links to dim_patient |
| DepartmentID | Whole number | Links to dim_department |
| DoctorID | Whole number | Links to dim_doctor |
| AdmissionDate | Date | Day the patient was admitted |
| AdmissionHour | Whole number | Hour of admission, 0 to 23 |
| AdmissionType | Text | Emergency, Elective or Maternity |
| DischargeDate | Date | Day the patient left |
| LengthOfStayDays | Whole number | Nights in hospital, 0 for same-day |
| DiagnosisGroup | Text | Main condition group, for example Pneumonia or Sepsis |
| DischargeDestination | Text | Home, Home with Support, Care Home, Transfer or Died |
| Died | 0 or 1 | 1 if the patient died during the stay |
| Readmitted30Days | 0 or 1 | 1 if the patient was readmitted within 30 days |
| Income_GBP | Currency | Income the hospital receives for the stay |
| Cost_GBP | Currency | Total cost of the stay, staff pay included |
| PatientSatisfaction_1to5 | Whole number | Survey score from 1 to 5. Blank if the patient did not respond |

## fact_ae_attendances

| Column | Type | Description |
|---|---|---|
| AttendanceID | Whole number | Unique attendance code |
| PatientID | Whole number | Links to dim_patient |
| ArrivalDateTime | Date and time | When the patient arrived |
| ArrivalDateKey | Whole number | Arrival date as yyyymmdd, links to dim_date |
| TriageCategory | Whole number | Urgency from 1 (most urgent) to 5 (least urgent) |
| ArrivalMode | Text | Walk-in, Ambulance or GP Referral |
| MinsToTriage | Whole number | Minutes from arrival to nurse assessment |
| MinsToDoctor | Whole number | Minutes from arrival to seeing a doctor |
| TotalMinsInAE | Whole number | Minutes from arrival to leaving A&E |
| Outcome | Text | Discharged, Admitted, Transferred or Left Without Being Seen |

## fact_outpatient

| Column | Type | Description |
|---|---|---|
| AppointmentID | Whole number | Unique appointment code |
| PatientID | Whole number | Links to dim_patient |
| AppointmentDate | Date | Day of the appointment |
| Specialty | Text | Clinic specialty, for example Cardiology or Mental Health |
| AppointmentType | Text | First or Follow-up |
| ReferralDate | Date | Day the GP referred the patient. Some dates fall before 2022 |
| WaitDays | Whole number | Days from referral to appointment |
| Status | Text | Attended, DNA (did not attend) or Cancelled |

## fact_rtt_referrals

| Column | Type | Description |
|---|---|---|
| PathwayID | Whole number | Unique pathway code |
| PatientID | Whole number | Links to dim_patient |
| Specialty | Text | Orthopaedics, Cardiology, General Surgery, Oncology or Respiratory |
| ReferralDate | Date | Day the GP referred the patient |
| TreatmentDate | Date | Day treatment started. Blank if the patient is still waiting |
| WeeksWaiting | Whole number | Weeks from referral to treatment, or to 31 December 2025 if still waiting |
| Status | Text | Completed or Still Waiting |

## fact_bed_occupancy

| Column | Type | Description |
|---|---|---|
| DateKey | Whole number | Date as yyyymmdd, links to dim_date |
| DepartmentID | Whole number | Links to dim_department |
| AvailableBeds | Whole number | Beds the department has |
| OccupiedBeds | Whole number | Beds in use that day |
| DelayedDischarges | Whole number | Patients ready to leave but still in a bed |

## fact_staffing

| Column | Type | Description |
|---|---|---|
| MonthStart | Date | First day of the month, used as the month label |
| DepartmentID | Whole number | Links to dim_department |
| BudgetedFTE | Decimal | Full-time-equivalent staff the department should have |
| ActualFTE | Decimal | Full-time-equivalent staff the department has |
| AgencyHours | Whole number | Hours worked by agency staff |
| StaffIncidents | Whole number | Staff safety incidents reported |
| TrainingNonCompliantStaff | Whole number | Staff with out-of-date mandatory training |
| SicknessRatePct | Decimal | Share of working time lost to sickness, stored as a percentage (4.7 means 4.7%) |
| LeaversFTE | Decimal | FTE who left during the month |
| StaffCost_GBP | Currency | Pay cost linked to inpatient activity, part of the total cost in fact_admissions |

---

## Notes

- Blank values are meaningful. A blank `PatientSatisfaction_1to5` means no response, and a blank `TreatmentDate` means the patient is still waiting. These blanks should remain as they are and should not be replaced with zero.
- FTE stands for full-time equivalent and it counts how much work staff do, measured in units of one full-time work. A person contracted for 22.5 hours of a 37.5-hour week is 0.6 FTE. In this dataset, the FTE columns are monthly snapshots and should be averaged across months. They are not intended to be summed up.
- `SicknessRatePct` is already a percentage. Unlike the other rates used in the report, it does not need to be converted from a decimal into a percentage.
- For Emergency Medicine, `StaffCost_GBP` includes A&E staff and is not tied to admission cost. Leave it out of pay-share ratios.
