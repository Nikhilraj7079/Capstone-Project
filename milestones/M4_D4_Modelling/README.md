# M4 / D4 — Model Training and Forecasting

**Status: COMPLETED — updated source files received 7-Dec-2026.**

## Scope
Train and compare forecasting approaches for IndiGo's next-quarter **EBITDA Margin**. The target is `Target_Next_Q_EBITDA`, created by shifting EBITDA Margin forward by one quarter. PAT Margin is not the target in this assignment.

## Latest D4 artifacts received
- **Expanded report:** `ANCP_T##_D4_Expanded_Model_Training_Report(3).pdf` (5 pages).
- **Updated notebook:** `ML_Model_Training(8).ipynb`.
- The report and notebook above are the latest D4 source versions supplied on 7-Dec-2026. Earlier versions remain historical and should not be treated as the latest files.

## Dataset and feature engineering
- 38 raw quarterly observations covering 2017 Q1–2026 Q2.
- 34 usable supervised observations after target shifting and lag/rolling feature creation.
- Ten model features: current EBITDA Margin, EBITDA lag 1, two-quarter EBITDA rolling average, current and lagged USD/INR, current and lagged monthly oil benchmark quarterly mean, two-quarter oil rolling average, CPI inflation quarterly mean and WPI inflation quarterly mean.
- The oil benchmark is a proxy; it is not confirmed as IndiGo's actual ATF purchase cost.

## Training design
Chronological split with no random shuffling:
| Partition | Share | Rows | Purpose |
|---|---:|---:|---|
| Training | 60% | 20 | Fit models and preprocessing |
| Validation | 20% | 7 | Select model using validation MAE |
| Test | 20% | 7 | Final held-out evaluation |

Scaling for Ridge, Lasso and Elastic Net is fitted within training-only pipelines.

## Candidate models
Nine approaches are documented: Seasonal Naive, Historical Mean, Ridge, Lasso, Elastic Net, Random Forest, Gradient Boosting, XGBoost (optional if package is unavailable) and ETS.

## Recorded model outcome
- **Selected model:** Seasonal Naive, based on the lowest validation MAE.
- **Validation:** MAE 7.470, RMSE 8.187, MASE 0.448.
- **Held-out test:** MAE 3.948, RMSE 4.714, MASE 0.237.
- Historical Mean test metrics: MAE 12.948, RMSE 14.347, MASE 0.777.
- Reconstructed all-model test comparison in the report is explicitly distinguished from the notebook's saved numerical test-results table.
- **Notebook point forecast:** 29.93 EBITDA Margin units. This is a point estimate, not a guarantee or confidence interval. The report flags that current-quarter inputs must be available at the forecast cutoff.

## Reproducibility and handoff controls
- Notebook expects `EDA ANALYSIS.xlsx`, worksheet `Sheet1`, including the monthly oil benchmark quarterly-mean field.
- The exact workbook hash/version and original model-run timestamp are not established by the supplied report; preserve these as reproducibility controls.
- The report describes the 29.93 forecast as conditional on the latest row's inputs being available at forecast time.
- The D5 evaluation record separately documents a corrected forecast under its stated alignment. Do not silently replace the D4 submitted output; retain the distinction between D4's recorded 29.93 and the D5 corrected value.
- The dataset is small; model rankings are exploratory and should be revisited with additional quarters and rolling-origin evaluation.

## Folder map
- `01_INPUTS/` — input data contracts and source lineage.
- `02_WORKING/` — working notebook and code.
- `03_DELIVERABLES/` — formal D4 report.
- `04_EVIDENCE/` — experiment log, environment and run instructions.
- `experiments/`, `src/`, `tests/` — structured modelling pipeline; legacy PAT-margin records remain separate.

## Exit status
D4 is recorded as completed for the capstone milestone. Workbook pinning, clean-run reproducibility and forecast-origin availability remain explicit controls for downstream deployment.
