# 02 · Preprocessing

Turns the extracted tables into a clean model-ready dataset.

| Notebook | What it does | Credit |
|---|---|---|
| `01_features_cleaning_final_dataset_steps5-7` | 2-hour windowed feature table (up to 48 h); merges arterial-line and cuff blood pressure; feature selection; missing-value handling (carry-forward, then random values within normal reference ranges, fully-alert GCS defaults) | **Citra Yasin Akbar Fadhlika (Afa)** |
| `02_bridge_one_row_per_patient` | Keeps one row per patient, the window ending at 24 h, so no patient spans train and test and nothing after the prediction point leaks in | **Jonathan Salazar** |

**Hands on:** `Final_X` (many rows per patient), then `data` (one row per patient).
