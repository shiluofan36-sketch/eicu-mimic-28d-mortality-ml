# 28-day mortality prediction in older neurocritical patients (eICU-CRD -> MIMIC-IV)

Analysis code for the manuscript:

> **Machine Learning for Predicting 28-Day Mortality in Older Patients with Neurocritical Illness Using eICU-CRD and MIMIC-IV**

## What the notebook does

`28d_mortality_modeling.ipynb` runs the full pipeline end to end:

1. Cohort construction from eICU-CRD (development) and MIMIC-IV (external validation).
2. Preprocessing: exclusion of predictors with > 30% missingness, training-set-only imputation and scaling, one-hot encoding.
3. Feature selection: univariable screening (t test / chi-square) followed by L1-penalized (Lasso) logistic regression tuned by 10-fold cross-validation.
4. Model development: nine algorithms (RF, DT, GBDT, XGBoost, LightGBM, SVM, LR, Gaussian NB, KNN), grid search with 10-fold cross-validation.
5. Stacking: all 15 non-empty combinations of the four top-ranked base learners, meta-learner = logistic regression; the final model (GBDT+RF) is chosen by a pre-specified out-of-fold rank rule.
6. Evaluation: discrimination (AUC with bootstrap confidence intervals, DeLong test), calibration and Brier score, decision curve analysis, and threshold selection.
7. External validation in MIMIC-IV, including the shift in model ranking and in the operating threshold.
8. Interpretation: SHAP global importance, dependence plots, and individual force/waterfall plots.

## Data

**No patient-level data are included in this repository.**

The two source databases are available from PhysioNet to credentialed users who complete the required training and sign the data use agreement:

- eICU-CRD: https://physionet.org/content/eicu-crd/
- MIMIC-IV: https://physionet.org/content/mimiciv/

Under the PhysioNet data use agreements the source data, and patient-level extracts derived from them, cannot be redistributed.

To rerun the notebook, place the two extracted tables next to it:

```
eicu_cleaned_dataset.csv        # development cohort
mimic_cleaned_gcs_le12.csv      # external cohort
```

## Requirements

- Python 3.11
- scikit-learn 1.9.0, XGBoost 3.2.0, LightGBM 4.7.0, SHAP 0.44.1
- pandas, numpy, scipy, matplotlib, seaborn, imbalanced-learn, umap-learn

## Notes

- Notebook outputs have been cleared; run the cells sequentially to reproduce them.
- Input file names are as used in the manuscript analysis; adjust the `read_csv` paths if your local layout differs.
- Some figure-export cells write to a local `./new-figs/` directory; change or create that path as needed.

## Citation

Shi L, Li Z, Li S, Li W, Yan N, Yuan S. Machine learning for predicting 28-day mortality in older patients with neurocritical illness using eICU-CRD and MIMIC-IV. Manuscript under review, *Journal of Critical Care*, 2026.
