# Skin disease classification with ensemble learning

Two datasets, one notebook, same structure as the diabetes notebook:

* **Dermatology** (UCI) - 366 patients, 34 clinical + histopathological features, 6 diagnoses
* **Skin Cancer HAM10000 (metadata only)** - 10,015 lesions, age / sex / body site, 7 diagnoses.
  No image data and no image column is used (`image_id` is dropped; `dx_type` is dropped as leakage;
  `lesion_id` is only used to group pictures of the same lesion in the same fold).

## Folder content

| Path | What it is |
|---|---|
| `Ensemble_Learning_Dermatology_HAM10000.ipynb` | the notebook, already executed (all outputs saved) |
| `Report_Ensemble_Learning_Dermatology_HAM10000.pdf` | step-by-step explanation of everything the notebook does, with the real results |
| `data/dermatology.csv`, `data/HAM10000_metadata.csv` | the two datasets |
| `results/` | every table (CSV) and figure (PNG) written by the notebook |
| `requirements.txt` | Python packages |

## How to run

1. `pip install -r requirements.txt`
2. Keep the two CSV files in `data/` (in Colab: upload them next to the notebook, it also looks in the current folder).
3. Open the notebook and choose *Run all* (about 5-8 minutes on a laptop, seeded with `RANDOM_STATE = 42`).

## Notebook sections

1 Imports - 2 Dataset configuration - 3 Loading and cleaning - 4 EDA - 5 CART / Gini check -
6 Models and protocol (10 models, stratified / grouped 5-fold CV) - 7 Model comparison and ranks -
8 Hold-out evaluation (confusion matrix, permutation importance) - 9 SMOTE - 10 Hyper-parameter tuning -
11 Per-class decision weights - 12 Final comparison - Critical analysis.

## Notes

* All metrics are macro-averaged because both targets are multiclass and imbalanced.
* XGBoost is optional. The saved outputs were produced **without** it (10 models); if `xgboost` is installed
  the notebook adds it as an 11th model and it is also included in Voting and Stacking, so small differences
  in those numbers are possible.
* SMOTE is implemented inside the notebook (`SMOTEClassifier`), no `imbalanced-learn` needed.
