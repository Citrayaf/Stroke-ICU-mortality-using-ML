# Predicting In-Hospital Mortality in ICU Stroke Patients with Machine Learning

**A MIMIC-IV digital phenotyping cohort study**

One of my Group project.

![Python](https://img.shields.io/badge/python-3.13-blue) ![Data](https://img.shields.io/badge/data-MIMIC--IV%20v3.1%20%2B%20MIMIC--IV--Note%20v2.2-lightgrey) ![Status](https://img.shields.io/badge/status-course%20project-orange)

> **Not a clinical tool.** This is a group project built on a public research database. Nothing here should be used for patient care.

---

## Overview

Stroke is a major global health burden, with about 11.9 million new cases recorded in 2021. For patients admitted to the intensive care unit (ICU), early mortality prediction can help clinicians prioritise monitoring and targeted interventions.

A practical obstacle is identifying *which* patients have a stroke at prediction time: ICD diagnosis codes are assigned at discharge, so they are not available in real time. This project therefore asks:

> **Can clinical data from the first 24 hours of an ICU stay predict in-hospital death in stroke patients who are themselves identified by a rule (a "digital phenotype") that also uses only data available at that time?**

We (1) built a rule-based stroke cohort from MIMIC-IV without using ICD codes, (2) turned the first 24 hours of ICU data into model features, (3) trained four models next to a simple baseline score, and (4) evaluated them with a focus on uncertainty, calibration, threshold stability and subgroup behaviour, not only AUROC.

## Key results

| Model | Test AUROC [95% CI] | Median AUROC over 20 repeated splits |
|---|---|---|
| Baseline (age, SOFA, GCS) | 0.73 [0.67, 0.78] | 0.71 |
| **Logistic regression (selected)** | **0.89 [0.86, 0.92]** | **0.87** |
| Random forest | 0.89 [0.86, 0.92] | 0.86 |
| XGBoost | 0.88 [0.84, 0.91] | 0.85 |
| SVM | 0.86 [0.81, 0.90] | 0.84 |

- **Cohort:** 2,725 stroke ICU stays identified by the rule, of which 2,720 patients (500 deaths, 18.4%) had a feature row at the 24-hour prediction point.
- **All four models clearly beat the baseline** (paired AUROC differences +0.13 to +0.16) and met the pre-set criterion of AUROC ≥ 0.80. Apart from logistic regression being slightly ahead of the SVM, the models cannot be told apart statistically.
- **Model choice:** logistic regression was selected by a rule fixed in advance (beat the baseline, within one standard error of the best validation AUROC, calibration slope between 0.8 and 1.2, then simplest model). Random forest and XGBoost failed the calibration condition.
- **Operating point (illustration only):** at its validation-chosen threshold, logistic regression flagged 31% of test patients and caught 84 of 103 deaths (sensitivity 0.82, PPV 0.49, specificity 0.80). About half of flagged patients survived, so a flag should trigger a clinical *review*, not an intervention.
- **Fragility:** the validation set holds only 49 deaths (below the rule-of-thumb of 100), so thresholds and the model choice are fragile. The repeated-split medians are the numbers to quote; the single test split sits at the favourable end of the range.

### Figures

| | |
|---|---|
| ![AUROC](docs/figures/fig1_auroc_with_ci.png) | ![ROC and PR](docs/figures/fig2_roc_and_precision_recall.png) |
| ![Calibration](docs/figures/fig3_calibration.png) | ![Decision curve](docs/figures/fig4_decision_curve.png) |
| ![Threshold stability](docs/figures/fig5_threshold_stability.png) | |

## Study design

- **Time zero (T0):** start of each patient's first ICU stay. **Prediction point:** T0 + 24 hours.
- **Eligibility:** adult, first ICU stay, still alive and in the ICU at the prediction point. Patients who died or left the ICU before 24 hours are not in the cohort.
- **Outcome:** in-hospital death after the prediction point.
- **Features:** 42 clinical variables from 2-hour observation windows: blood pressure, labs (creatinine, haemoglobin, INR, platelets, WBC), Glasgow Coma Scale, SOFA, antiplatelet / nimodipine / thrombolytic treatment, ventilation type, vasopressors and surgical procedure count. Each patient contributes a single row from the window ending at 24 hours.
- **Leakage control:** the split is by patient (70% train / 10% validation / 20% test), and imputation is fitted on the training set only. Comorbidities were deliberately removed because they come from the same admission and may include diagnoses coded after the prediction point.

## Repository structure

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/                          # no data committed (see data/README.md)
├── docs/figures/                  # result figures used in this README
└── notebooks/
    ├── full_pipeline.ipynb        # whole pipeline, run top to bottom in Colab
    ├── 01_data_acquisition/       # setup, cohort (digital phenotype), label, extraction
    ├── 02_preprocessing/          # windowed features, cleaning, bridge to one row per patient
    ├── 03_eda/                    # exploratory data analysis
    ├── 04_modelling/              # LR, RF, XGBoost, SVM
    ├── 05_evaluation/             # evaluation and report figures
    └── 06_summary/                # findings, limitations, environment, AI declaration
```

Each notebook folder has its own `README.md` listing who wrote what.

## Pipeline and credits

This was a four-person project. The notebook was written in separate blocks by different members and joined. **each section below is credited to the person who wrote it.**

| # | Section | Notebook (folder) | What it does | Credit |
|---|---|---|---|---|
| 0 | Setup and BigQuery login | [`01_setup_and_bigquery`](notebooks/01_data_acquisition/01_setup_and_bigquery.ipynb) | Imports, settings, Google login, query helper. | Shared group setup; integration edits by **Jonathan Salazar** |
| 1 | Step 2: Cohort / digital phenotype | [`02_cohort_digital_phenotype_step2`](notebooks/01_data_acquisition/02_cohort_digital_phenotype_step2.ipynb) | Builds the stroke cohort with the rule *impaired consciousness AND ≥ 12 neuro checks AND non-negated stroke wording in a head-imaging report*. Checks the rule against ICD codes (used only as a yardstick). | Created and edited by **Jonathan Salazar**; handed over to **Citra Yasin Akbar Fadhlika (Afa)** |
| 2 | Steps 3–4: Label and extraction | [`03_label_and_extraction_steps3-4`](notebooks/01_data_acquisition/03_label_and_extraction_steps3-4.ipynb) | Outcome label; SQL extraction of profile, blood pressure, labs, treatments and GCS / SOFA / SAPS-II from MIMIC-IV, keeping only data stored by the prediction point. | **Citra Yasin Akbar Fadhlika (Afa)** |
| 3 | Steps 5–7: Features, cleaning, final dataset | [`01_features_cleaning_final_dataset_steps5-7`](notebooks/02_preprocessing/01_features_cleaning_final_dataset_steps5-7.ipynb) | 2-hour windowed feature table; merges arterial-line and cuff blood pressure; feature selection; missing-value handling. | **Citra Yasin Akbar Fadhlika (Afa)** |
| 4 | Bridge | [`02_bridge_one_row_per_patient`](notebooks/02_preprocessing/02_bridge_one_row_per_patient.ipynb) | Keeps one row per patient (the window ending at 24 h) so no patient spans train and test and no post-prediction data leaks in. | **Jonathan Salazar** |
| 5 | Step 8: Exploratory data analysis | [`01_exploratory_data_analysis_step8`](notebooks/03_eda/01_exploratory_data_analysis_step8.ipynb) | Descriptive only: mortality by age group (Wilson intervals), missingness before and after filling, distributions, treatment frequencies, correlations, data checks. | **Kevin Zheng** |
| 6 | Step 9: Models | [`01_models_step9`](notebooks/04_modelling/01_models_step9.ipynb) | Patient-level 70/10/20 split, median imputation, and logistic regression, random forest, XGBoost and SVM. | **Scofield Huang** |
| 7 | Step 10: Evaluation | [`01_evaluation_step10`](notebooks/05_evaluation/01_evaluation_step10.ipynb) | Baseline, pre-specified model-selection rule, bootstrap CIs, threshold choice and stability, clinical workload, calibration, subgroups, 20 repeated splits, SHAP. | **Jonathan Salazar** |
| 8 | Step 11: Report figures | [`02_report_figures_step11`](notebooks/05_evaluation/02_report_figures_step11.ipynb) | The five result figures above. | **Jonathan Salazar** |
| 9 | Summary and environment | [`01_summary_and_environment`](notebooks/06_summary/01_summary_and_environment.ipynb) | Findings, limitations, next steps, package versions, AI declaration. | Group; assembled by **Jonathan Salazar** |

The section notebooks share variables, so they are for reading and attribution. To run the whole pipeline, use [`notebooks/full_pipeline.ipynb`](notebooks/full_pipeline.ipynb) in Google Colab. The code is unchanged from the group notebook; only outputs were cleared.

### Contributors

Contributions use the [CRediT](https://credit.niso.org/) taxonomy, as in the project report.

**Citra Yasin Akbar Fadhlika**
- Constructed and executed the SQL extraction pipelines (Data Curation).
- Developed the data preprocessing workflows that prepare the dataset for modelling (Software; Formal Analysis).
- Evaluated the stroke cohort characteristics (Investigation).
- Drafted the Data preparation, Ethics statement, Data cleaning and Cohort characteristics sections of the report, and parts of the Discussion and Conclusion (Writing, original draft).

**Jonathan Salazar**
- Created and edited the cohort definition (Step 2), and designed the prediction timeline and study design figure (Methodology; Visualization).
- Designed the evaluation protocol and wrote the evaluation code and figures (Methodology; Software; Formal Analysis; Visualization).
- Wrote the bridge between the feature table and the models, assembled the combined notebook, and ran it end to end to check the reported numbers (Software; Validation).
- Helped coordinate group discussions and project aims (Project administration; Conceptualization).
- Drafted the Study overview, Model evaluation, Test-set performance, Discussion and Conclusion (Writing, original draft).

**Kevin Zheng**
- Developed the exploratory analysis (Step 8): window retention, patient-level and age-specific mortality with Wilson intervals, predictor distributions and correlations, missingness comparison, and data-quality checks (Software; Formal Analysis; Visualization; Validation).
- Drafted the Introduction and Exploratory data analysis sections (Writing, original draft).

**Scofield Huang**
- Developed and revised the four models: logistic regression, random forest, XGBoost and SVM (Software; Methodology).
- Performed feature selection and patient-level data splitting to prevent leakage, and applied median imputation and standardisation (Methodology; Software).
- Trained the models and evaluated them on the validation set (Formal Analysis; Validation).
- Drafted parts of the Methods, Results, Discussion and Conclusion (Writing, original draft).

## Data availability

This project uses the following datasets from PhysioNet:

- **MIMIC-IV v3.1**: https://physionet.org/content/mimiciv/3.1/
- **MIMIC-IV-Note v2.2**: https://physionet.org/content/mimic-iv-note/2.2/

**The data is not included in this repository.** MIMIC contains de-identified but sensitive patient health records, and access is restricted under the PhysioNet Credentialed Health Data Use Agreement, which prohibits redistribution. Neither the raw data nor any patient-level derived data (including extracted note text, patient or stay IDs, dates, or output files with rows) is committed here.

### How to obtain the data

1. Create a PhysioNet account and become a credentialed user.
2. Complete the required human-subjects research training (CITI).
3. Sign the data use agreement for **each** dataset above. MIMIC-IV-Note is a separate PhysioNet project with its own agreement and its own BigQuery access request.
4. Request access via Google BigQuery on each PhysioNet page, using the same Google account you sign in with in Colab.

The pipeline queries MIMIC-IV directly in **Google BigQuery** (`mimiciv_3_1_hosp`, `mimiciv_3_1_icu`, `mimiciv_3_1_derived`, and `physionet-data.mimiciv_note`), so there is no local raw-data folder. See [`data/README.md`](data/README.md).

## Reproducing the results

1. Obtain access to both datasets as described above.
2. Open `notebooks/full_pipeline.ipynb` in **Google Colab**.
3. In the BigQuery login cell, replace `PROJECT_ID` with **your own** Google Cloud project ID.
4. **Run all, from the top.** Cells depend on earlier ones and should not be skipped or run out of order. Seeds are fixed (`RANDOM_STATE = 42`, `SEED = 42`).

**Tested environment (Google Colab):** Python 3.13, numpy 2.1.3, pandas 2.2.3, scipy 1.16.3, scikit-learn 1.6.1, xgboost 3.4.1, shap 0.52.0, matplotlib 3.10.0, seaborn 0.13.2, google-cloud-bigquery 3.45.2. See `requirements.txt`.

> **Before you commit any notebook you have run:** some Step 4 cells print sample patient rows. Clear all outputs first. The notebooks in this repo already have outputs removed.

## Limitations

- **Cohort definition.** The rule matches ICD stroke codes with sensitivity 0.32 (specificity 0.975, PPV 0.64), was developed against ICD rather than mortality, and was built **without neurologist validation**. ICD is a proxy, not ground truth.
- **Missing and filled data.** Labs are missing in about 87–91% of 2-hour windows before filling. Missing values are carried forward from earlier measurements, then early missing labs and blood pressure are filled with random values drawn from normal reference ranges, and GCS with fully-alert defaults. The final table does not flag which values were filled.
- **Small validation set.** 49 deaths in validation; thresholds for XGBoost and SVM were unstable, and the final-model choice itself is fragile.
- **Age.** Ranking performance was weaker in patients aged 80 and over (AUROC gap −0.11 across repeated splits).
- **False alarms.** About half of flagged patients survived (PPV 0.49).
- **Features.** The model uses the window ending at 24 hours (plus carried-forward values), not a summary of the whole 0–24 h period.
- **No external or temporal validation.** Single centre (MIMIC-IV), single prediction point.
- **Excluded predictors.** BMI (67% missing) and same-admission comorbidities were left out.

**Next steps:** comorbidities built from earlier admissions only; neurologist review of the phenotype; external and temporal validation (for example eICU); agreeing review volumes and actions with a clinician; prospective evaluation before any use in practice.

## Generative AI declaration

Generative AI tools were used during this project. **Claude** (Anthropic), **Gemini** (Google) and **Cogniti** (Physician LLM model) were used to help write and review parts of the notebook (planning, drafting and debugging code, and testing the combined notebook on simulated data), to provide reference "normal" ranges for filling missing values (Step 6), and to draft and edit text for the Results and Model evaluation sections of the report. They were also used for grammar checks, refining English prose, and improving clarity.

All AI-assisted outputs were checked by the authors against the notebook results. All code was run on the MIMIC-IV data and checked by the group members. Each block's author takes responsibility for their block, and the group takes responsibility for the final content.

## References

1. Feigin VL, Brainin M, Norrving B, Martins SO, Pandian J, Lindsay P, et al. World Stroke Organization: Global Stroke Fact Sheet 2025. *International Journal of Stroke*. 2025;20(2):132-44.
2. Johnson A, Bulgarelli L, Pollard T, Gow B, Moody B, Horng S, et al. MIMIC-IV (version 3.1). PhysioNet. 2024. https://doi.org/10.13026/kpb9-mt58
3. Cummins JA, Gerber BS, Fukunaga MI, et al. In-hospital mortality prediction among intensive care unit patients with acute ischemic stroke: a machine learning approach. *Health Data Sci*. 2025;5:0179.
4. Abdollahi A, Ashrafi N, Ma X, et al. Advanced predictive modeling for enhanced mortality prediction in ICU stroke patients using clinical data. *PLoS One*. 2025;20:e0323441.
5. Kapoor S, Narayanan A. Leakage and the reproducibility crisis in machine-learning-based science. *Patterns*. 2023;4:100804.
6. Johnson AEW, Bulgarelli L, Shen L, Pollard TJ, Horng S, Celi LA, et al. MIMIC-IV, a freely accessible electronic health record dataset. *Scientific Data*. 2023;10(1):1. https://doi.org/10.1038/s41597-022-01899-x
7. Pollard T, Moody BE, Lehman LwH, Gow BJ, Fernandes C, Xie C, et al. PhysioNet as a global platform for biomedical research. *Nature Health*. 2026;1(8):792-5. https://doi.org/10.1038/s44360-026-00096-z
8. Johnson A, Pollard T, Horng S, Celi LA, Mark R. MIMIC-IV-Note: Deidentified free-text clinical notes (version 2.2). PhysioNet. 2023. https://doi.org/10.13026/1n74-ne17
9. Munakomi S, Margetis K, Iverson LM. Glasgow Coma Scale. In: *StatPearls*. Treasure Island (FL): StatPearls Publishing; 2026. https://www.ncbi.nlm.nih.gov/books/NBK513298/
10. Slater K, Bradlow W, Motti DF, Hoehndorf R, Ball S, Gkoutos GV. A fast, accurate, and generalisable heuristic-based negation detection algorithm for clinical text. *Computers in Biology and Medicine*. 2021;130:104216.
11. Starbuck C. Logistic Regression. Cham: Springer International Publishing; 2023. p. 223-38. https://doi.org/10.1007/978-3-031-28674-2_12
12. Breiman L. Random Forests. *Machine Learning*. 2001;45(1):5-32. https://doi.org/10.1023/A:1010933404324
13. Chen T, Guestrin C. XGBoost: A Scalable Tree Boosting System. In: *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*. 2016. p. 785-794. https://doi.org/10.1145/2939672.2939785
14. Cortes C, Vapnik V. Support-vector networks. *Machine Learning*. 1995;20:273-97.
15. Hanley JA, McNeil BJ. The meaning and use of the area under a receiver operating characteristic (ROC) curve. *Radiology*. 1982;143:29-36.
16. Saito T, Rehmsmeier M. The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. *PLoS One*. 2015;10:e0118432.
17. Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW, et al. Calibration: the Achilles heel of predictive analytics. *BMC Med*. 2019;17:230.
18. Brier GW. Verification of forecasts expressed in terms of probability. *Mon Weather Rev*. 1950;78:1-3.
19. DiCiccio TJ, Efron B. Bootstrap confidence intervals. *Stat Sci*. 1996;11(3):189-228.
20. Vincent JL, Moreno R, Takala J, et al. The SOFA (Sepsis-related Organ Failure Assessment) score to describe organ dysfunction/failure. *Intensive Care Med*. 1996;22:707-10.
21. Teasdale G, Jennett B. Assessment of coma and impaired consciousness: a practical scale. *Lancet*. 1974;2:81-4.
22. Vergouwe Y, Steyerberg EW, Eijkemans MJC, et al. Substantial effective sample sizes were required for external validation studies of predictive logistic regression models. *J Clin Epidemiol*. 2005;58:475-83.
23. Collins GS, Ogundimu EO, Altman DG. Sample size considerations for the external validation of a multivariable prognostic model: a resampling study. *Stat Med*. 2016;35:214-26.
24. Lundberg SM, Lee SI. A unified approach to interpreting model predictions. In: *Advances in Neural Information Processing Systems 30*. 2017. p. 4765-74.

## Ethics

Use of MIMIC-IV was approved by the Institutional Review Boards of Beth Israel Deaconess Medical Center and the Massachusetts Institute of Technology. The authors completed the required CITI training and signed the PhysioNet Data Use Agreement to access the data.

## Citation

If you use this work, please also cite the original datasets (references 2, 6 and 8 above).


