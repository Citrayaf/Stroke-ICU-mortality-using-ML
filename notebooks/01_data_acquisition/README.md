# 01 · Data acquisition

Everything that gets data out of MIMIC-IV and into dataframes.

| Notebook | What it does | Credit |
|---|---|---|
| `01_setup_and_bigquery` | Imports, settings, Google login, query helper | Shared group setup; integration edits by **Jonathan Salazar** |
| `02_cohort_digital_phenotype_step2` | Builds the stroke cohort with a rule that uses no ICD codes (impaired consciousness AND at least 12 neuro checks AND non-negated stroke wording in a head-imaging report), then checks it against ICD codes | Created and edited by **Jonathan Salazar**; handed over to **Citra Yasin Akbar Fadhlika (Afa)** |
| `03_label_and_extraction_steps3-4` | Outcome label, then extraction of profile, blood pressure, labs, treatments and GCS / SOFA / SAPS-II, keeping only data stored by the 24 h prediction point | **Citra Yasin Akbar Fadhlika (Afa)** |

**Needs:** PhysioNet credentialed access to MIMIC-IV v3.1 and MIMIC-IV-Note v2.2 on BigQuery (see `../../data/README.md`).
**Hands on:** `cohort_df`, then one dataframe per data type.

> Some Step 4 cells print patient rows when run. Clear outputs before committing.
