# Diabetes 30-Day Readmission: Data Quality, Replication and Prediction

> **Status:** Analysis complete through final test-set evaluation. Calibration, explainability and fairness checks in progress.

## Summary
- **69,987 patients** derived from 101,766 hospital encounters through a documented, QC-driven cohort process (16 logged findings).
- **Replication of a published study (Strack et al., 2014):** after adjustment, HbA1c testing was **not independently associated** with 30-day readmission. The raw difference was explained by who gets tested.
- **Strongest predictors:** prior inpatient admissions (OR 1.57 per admission) and discharge somewhere other than home (OR 1.71).
- **Prediction:** a pre-selected logistic regression achieved **AUROC 0.630 (95% CI 0.611-0.649)** on a held-out test set used once, matching a gradient-boosted tree model, so the simpler, interpretable model was chosen.

## Question
Among adult inpatients with diabetes, which factors are associated with readmission within 30 days of discharge, and how well can that risk be flagged at discharge?

## Data
- **Source:** [Diabetes 130-US Hospitals for Years 1999-2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) (UCI Machine Learning Repository; also on Kaggle).
- 101,766 inpatient encounters for 71,518 patients across 130 US hospitals; 50 variables covering demographics, admission details, ICD-9 diagnoses, lab tests, 23 diabetes medications and readmission status.
- Raw data is not stored in this repository. Download `diabetic_data.csv` and `IDs_mapping.csv` into `data/raw/`.
- **Reference study:** Strack B, et al. (2014). *Impact of HbA1c Measurement on Hospital Readmission Rates: Analysis of 70,000 Clinical Database Patient Records.* BioMed Research International.

## Approach
1. **Data audit:** structure, missingness, coding and consistency checks, each logged in [`docs/qc_findings_log.md`](docs/qc_findings_log.md) with record counts and decisions.
2. **Cohort derivation:** documented exclusions with counts at every step.
3. **Feature derivation:** clinically grouped variables following the reference study, verified with unit tests and reconciliation checks.
4. **Pre-specified analysis plan:** [`docs/analysis_plan.md`](docs/analysis_plan.md), locked and tagged (`plan-v1.0`) before any model was fitted.
5. **Replication:** multivariable logistic regression and an HbA1c x diagnosis interaction test.
6. **Prediction:** 70/15/15 stratified split (seed 42), model comparison on validation, single evaluation of the pre-selected model on the test set.

## Data audit: key findings
1. **Default CSV loading would have deleted the main exposure.** The dataset writes `"None"` to mean *test not performed*. pandas' default reader converts it to missing, which wrongly flagged 84,748 HbA1c values (83%) and 96,420 glucose values as missing, while leaving the real missing marker (`?`) as text. Fixed with `keep_default_na=False, na_values=["?"]` and verified against the original counts.
2. **Deceased and hospice patients.** 1,652 encounters ended in death and 771 in hospice discharge. Consistency check passed: no deceased patient was recorded as readmitted. Hospice patients were readmitted at 5.6%, half the 11.2% average, reflecting different care goals. Both groups were excluded.
3. **Repeat patients.** 16,773 patients (23.5%) had more than one encounter, accounting for 46.2% of rows (maximum 40 for one patient). Keeping one encounter per patient lowered the readmission rate from 11.4% to 9.0% and prevents the same patient appearing in both training and test data.
4. **Hidden missing values.** Codes meaning NULL, Not Mapped or Unknown are stored as numbers, so standard missingness checks miss them: admission type was 11.3% unknown, admission source 7.2% and discharge disposition 4.6%. Grouped into explicit "Unknown" levels.
5. **Missing race is not random.** Patients with no recorded race were readmitted less often (7.4% vs 9.2% for Caucasian patients in the cohort); kept as a separate category rather than dropped.
6. **"Medication changed" has two meanings.** 45% of encounters flagged as a medication change (14,244 of 31,495) had no dose change in any drug column, consistent with the field also capturing drug switches.
7. **Sparse and skewed variables.** Weight was 96.9% missing and dropped. 15 of 23 medications were used by under 1% of patients (3 never). Prior emergency visits had a median of 0 but a maximum of 76; extreme values were retained and capped at the 99th percentile for logistic models only.

## Cohort derivation
| Step | Rule | Encounters | Removed | 30-day readmission % |
|---|---|---|---|---|
| 0 | All encounters | 101,766 | | 11.2 |
| 1 | Exclude deaths and hospice discharges | 99,343 | 2,423 | 11.4 |
| 2 | Exclude unknown/invalid sex | 99,340 | 3 | 11.4 |
| 3 | Keep first encounter per patient | **69,987** | 29,353 | **9.0** |

Assumption: `encounter_id` increases over time, so the lowest ID is the earliest encounter (the dataset contains no dates).

## Analysis variables
| Variable | Definition |
|---|---|
| Outcome | Readmitted within 30 days (`<30`) = 1; after 30 days or not readmitted = 0 |
| HbA1c group (exposure) | Not measured (reference) / Normal / High, medication changed / High, medication not changed |
| Primary diagnosis | ICD-9 codes grouped into 9 categories following Strack et al.; verified with unit tests |
| Admission, discharge, specialty | Grouped levels with explicit "Unknown"/"Missing" categories |
| Medications | Number used (capped 3+), number dose-changed (capped 2+), insulin used, insulin adjusted |

Full definitions: [`docs/data_dictionary.md`](docs/data_dictionary.md).

## Results 1: replication of Strack et al. (2014)
**HbA1c testing vs readmission (reference: not measured)**
| HbA1c group | Patients | 30-day readmission | Unadjusted OR (95% CI) | Adjusted OR (95% CI) |
|---|---|---|---|---|
| Not measured | 57,141 | 9.1% | 1 (reference) | 1 (reference) |
| Normal | 3,741 | 8.6% | 0.94 (0.84-1.06) | 0.95 (0.85-1.07) |
| High, medication changed | 5,473 | 8.6% | 0.94 (0.86-1.04) | 0.97 (0.87-1.07) |
| High, medication not changed | 3,632 | 7.8% | 0.84 (0.74-0.95) | 0.91 (0.80-1.03) |

Adjusted for age, sex, race, admission source, discharge disposition, primary diagnosis, specialty, length of stay and prior inpatient admissions.

**Findings**
1. **No independent association overall.** After adjustment, no HbA1c group differed from untested patients (all 95% CIs include 1).
2. **Borderline evidence that the effect varies by diagnosis** (likelihood ratio test for HbA1c x diagnosis: chi2 = 35.83, df = 24, p = 0.057; not significant at the pre-specified 0.05 level). In diagnosis-specific models, testing was associated with lower readmission for injury (OR 0.60, 0.43-0.84) and respiratory admissions (OR 0.77, 0.62-0.96), but not circulatory admissions, the largest group (OR 1.03, 0.92-1.16). Only the injury result survives a Bonferroni correction for 9 comparisons. The musculoskeletal model did not converge and is not reported.
3. **Strongest adjusted predictors**
| Factor | Adjusted OR (95% CI) |
|---|---|
| Discharged other than home (vs home) | 1.71 (1.61-1.81) |
| Prior inpatient admissions (per admission, capped at [cap]) | 1.57 (1.51-1.63) |
| Age 60+ (vs 30-60) | 1.22 (1.15-1.30) |
| Length of stay (per day) | 1.03 (1.02-1.04) |
| Respiratory primary diagnosis (vs circulatory) | 0.74 (0.67-0.81) |
| Cardiology admitting specialty (vs internal medicine) | 0.78 (0.68-0.90) |

These are observational associations; residual confounding cannot be excluded.

## Results 2: prediction
**Model comparison (validation set, n = 10,498)**
| Model | AUROC | PR-AUC |
|---|---|---|
| Logistic regression (class-weighted) | 0.644 | 0.146 |
| Gradient-boosted trees (scikit-learn HistGradientBoosting, class-weighted) | 0.644 | 0.147 |
| No-skill baseline | 0.500 | 0.090 |

The more flexible tree model added no discrimination, suggesting the available variables carry mostly additive signal. Logistic regression was selected **before** test-set evaluation for interpretability.

**Final performance (held-out test set, n = 10,499; evaluated once)**
| Metric | Validation | Test | Test 95% CI | No-skill baseline |
|---|---|---|---|---|
| AUROC | 0.644 | 0.630 | 0.611-0.649 | 0.50 |
| PR-AUC | 0.146 | 0.152 | 0.137-0.171 | 0.09 |

Confidence intervals from 1,000 bootstrap resamples. Test performance is consistent with validation. Discrimination is modest, in line with published models on this dataset; the available variables lack known readmission drivers such as social support, medication adherence and follow-up care.

## Limitations
- US data from 1999-2008, coded in ICD-9; findings do not transfer directly to current Canadian hospitals.
- No social determinants of health and no post-discharge information.
- Readmissions to hospitals outside the network are not captured.
- No hospital identifier, so differences in recording practice between hospitals (e.g. the race missingness pattern) cannot be examined.
- Encounter order is inferred from `encounter_id`, as the data contains no dates.
- HbA1c was measured in only 16.7% of encounters, limiting conclusions about lab values themselves.
- Class weighting inflates raw predicted probabilities (mean 48% vs 9% observed); calibration is in progress.

## Repository structure
```
├── data/
│   ├── raw/                  # source CSVs (not committed)
│   └── processed/            # derived analysis dataset (not committed)
├── docs/
│   ├── analysis_plan.md      # pre-specified plan, tagged plan-v1.0
│   ├── data_dictionary.md
│   └── qc_findings_log.md    # 16 logged findings with counts and decisions
├── notebooks/
│   ├── 01_data_audit.ipynb
│   ├── 02_features.ipynb     # cohort derivation and feature engineering
│   └── 03_models.ipynb       # replication and prediction
└── outputs/
    ├── tables/               # results tables
    └── tableau/              # chart data for Tableau Public
```

## How to reproduce
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
Place `diabetic_data.csv` and `IDs_mapping.csv` in `data/raw/`, then run the notebooks in order. All random steps use seed 42.

*Note: on macOS, numpy may emit spurious "divide by zero / overflow in matmul" warnings from the Accelerate library during model fitting; inputs, coefficients and predictions were verified to be finite.*

## Next steps
- [x] Data audit and QC log
- [x] Cohort derivation
- [x] Feature derivation
- [x] Replication of Strack et al.
- [x] Prediction models and final test-set evaluation
- [ ] Calibration (Platt scaling fitted on validation, assessed on test)
- [ ] Explainability (permutation importance)
- [ ] Fairness: performance by age, sex and race groups
- [ ] Interactive Tableau Public dashboard