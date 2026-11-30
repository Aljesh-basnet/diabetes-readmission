# Data Dictionary

Source: Diabetes 130-US Hospitals 1999-2008 (UCI). Raw file `diabetic_data.csv`: 101,766 encounters, 50 variables.
Missing values in the source are coded as `?`. Coded "unknown" values (NULL, Not Mapped, etc.) are noted below. QC references point to [`qc_findings_log.md`](qc_findings_log.md).

## Raw variables used
| Variable | Type | Description | Values / coding | Notes |
|---|---|---|---|---|
| encounter_id | ID | Unique hospital encounter | Integer | Unique; used to order encounters (no dates in data) |
| patient_nbr | ID | Patient identifier | Integer | 71,518 patients; repeats across encounters (QC-002) |
| race | Categorical | Patient race | Caucasian, AfricanAmerican, Hispanic, Asian, Other, `?` | 2.2% missing; missingness not random (QC-008) |
| gender | Categorical | Sex | Female, Male, Unknown/Invalid | 3 Unknown/Invalid excluded (QC-005) |
| age | Ordinal | Age band | [0-10) ... [90-100) | No missing |
| weight | Ordinal | Weight band | Bands, `?` | 96.9% missing; dropped (QC-003) |
| admission_type_id | Code | Type of admission | 1 Emergency, 2 Urgent, 3 Elective, 4 Newborn, 5-8 Not available/NULL/Trauma/Not mapped | Decoded via IDs_mapping.csv; 11.3% unknown codes (QC-013) |
| discharge_disposition_id | Code | Discharge destination | 1 Home; 11, 19, 20, 21 Expired; 13, 14 Hospice; 18, 25, 26 Unknown; others transfers/care | Expired and hospice excluded (QC-001) |
| admission_source_id | Code | Source of admission | 7 Emergency room; 1-3 Referral; 9, 15, 17, 20, 21 Unknown; others transfers | 7.2% unknown codes (QC-013) |
| time_in_hospital | Integer | Length of stay (days) | 1-14 | No impossible values (QC-011) |
| payer_code | Categorical | Payer | Codes, `?` | 39.6% missing; not used in models (QC-007) |
| medical_specialty | Categorical | Admitting physician specialty | ~70 values, `?` | 49.1% missing (QC-006) |
| num_lab_procedures | Integer | Lab tests during encounter | 1-132 | |
| num_procedures | Integer | Non-lab procedures | 0-6 | |
| num_medications | Integer | Distinct medications given | 1-81 | |
| number_outpatient | Integer | Outpatient visits, prior year | 0-42 | Right-skewed (QC-011) |
| number_emergency | Integer | Emergency visits, prior year | 0-76 | Median 0, 99th percentile 3 (QC-011) |
| number_inpatient | Integer | Inpatient admissions, prior year | 0-21 | Strongest predictor |
| diag_1 | Code | Primary diagnosis (ICD-9) | Text codes incl. V and E codes, `?` | Grouped into 9 categories (QC-012) |
| diag_2, diag_3 | Code | Secondary diagnoses (ICD-9) | As diag_1 | Not used in models (QC-009) |
| number_diagnoses | Integer | Diagnoses recorded | 1-16 | |
| max_glu_serum | Categorical | Serum glucose test | None (not tested), Norm, >200, >300 | "None" is a value, not missing (QC-004); tested in 5.3% |
| A1Cresult | Categorical | HbA1c test result | None (not tested), Norm, >7, >8 | "None" is a value, not missing (QC-004); tested in 16.7% |
| 23 medication columns | Categorical | Each diabetes drug, e.g. metformin, insulin | No, Steady, Up, Down | 15 drugs used by <1%, 3 never (QC-016) |
| change | Categorical | Any change in diabetes medication | Ch, No | Includes dose changes and drug switches (QC-015) |
| diabetesMed | Categorical | Any diabetes medication prescribed | Yes, No | Consistent with drug columns (QC-015) |
| readmitted | Categorical | Readmission status | <30, >30, NO | Source of outcome (QC-010) |

## Derived analysis variables
Analysis dataset: 69,987 patients (one encounter each), saved as `data/processed/analysis.csv`.

| Variable | Definition | Levels (reference first) |
|---|---|---|
| readmit_30 | 1 if readmitted < 30 days, else 0 | 0, 1 (9.0% = 1) |
| hba1c_grp | A1Cresult combined with change, following Strack et al. | Not measured, Normal, High med changed, High med not changed |
| age_group | Age bands collapsed | 30-60, <30, >=60 |
| sex | From gender | Female, Male |
| race_grp | Hispanic and Asian merged into Other; missing kept | Caucasian, AfricanAmerican, Other, Missing |
| admission_type_grp | Codes 1/2/3; Newborn, Trauma and unknown codes merged (QC-014) | Emergency, Urgent, Elective, Other/Unknown |
| admission_source_grp | 7 = ER; 1, 2, 3 = Referral; NULL/unmapped = Unknown | Emergency room, Referral, Other, Unknown |
| discharge_grp | 1 = Home; 18, 25, 26 = Unknown; rest = Other | Home, Other, Unknown |
| discharge_rep | Home vs all others, for replication (matches Strack et al.) | Home, Other |
| specialty_grp | Surgery-* subspecialties combined; missing kept | Internal medicine, Cardiology, Family/general practice, Surgery, Other, Missing |
| diag1_group | diag_1 ICD-9 ranges (Strack et al.); V, E and missing codes = Other | Circulatory, Respiratory, Digestive, Diabetes, Injury, Musculoskeletal, Genitourinary, Neoplasms, Other |
| n_meds_used / n_meds_used_grp | Diabetes drugs prescribed (of 23); group capped at 3+ | 0-6 / 0, 1, 2, 3+ |
| n_meds_changed / n_meds_changed_grp | Drugs with dose Up or Down; group capped at 2+ | 0+ / 0, 1, 2+ |
| insulin_used | Insulin prescribed | 0, 1 |
| insulin_adjusted | Insulin dose Up or Down | 0, 1 |
| any_med_change | change = Ch (dose change or drug switch) | 0, 1 |
| on_diabetes_med | diabetesMed = Yes | 0, 1 |
| number_inpatient_cap, number_emergency_cap, number_outpatient_cap | Visit counts capped at the 99th percentile (logistic models only) | Integer |