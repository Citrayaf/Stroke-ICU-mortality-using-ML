# Data

**No data is included in this repository.**

This project uses **MIMIC-IV v3.1** and **MIMIC-IV-Note v2.2** from PhysioNet. Both contain de-identified but sensitive patient records, and access is restricted under the PhysioNet Credentialed Health Data Use Agreement, which prohibits redistribution. For that reason this folder is intentionally empty.

## How the pipeline gets its data

The notebooks query MIMIC-IV directly in **Google BigQuery**, so no raw files are downloaded locally:

| Source | BigQuery dataset |
|---|---|
| MIMIC-IV hospital module | `mimiciv_3_1_hosp` |
| MIMIC-IV ICU module | `mimiciv_3_1_icu` |
| MIMIC-IV derived tables | `mimiciv_3_1_derived` |
| MIMIC-IV-Note (radiology reports) | `physionet-data.mimiciv_note` |

## How to get access

1. Create a PhysioNet account and become a credentialed user.
2. Complete the required human-subjects research training (CITI).
3. Sign the data use agreement for each dataset:
   - MIMIC-IV v3.1: https://physionet.org/content/mimiciv/3.1/
   - MIMIC-IV-Note v2.2: https://physionet.org/content/mimic-iv-note/2.2/
4. On each PhysioNet page, use *Request access using Google BigQuery* in the Files section, with the same Google account you use in Colab. MIMIC-IV-Note needs its own request; without it the cohort step stops with a `403 Access Denied` error.

## Files the notebooks generate (never commit these)

Running the pipeline writes `stroke_feature_dataset.csv`, a patient-level table derived from MIMIC-IV. It is excluded by `.gitignore` and must not be shared, posted or committed.
