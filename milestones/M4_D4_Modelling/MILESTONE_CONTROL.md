# M4 / D4 — Model Training: Milestone Control

**Status: COMPLETED — latest D4 report and notebook received 7-Dec-2026.**

## Purpose and target
Train and compare forecasting baselines and candidate models for IndiGo's next-quarter EBITDA Margin. The notebook target is `Target_Next_Q_EBITDA`, created by shifting EBITDA Margin forward one quarter. PAT Margin is not the target.

## Latest D4 source artifacts
- Report: `ANCP_T##_D4_Expanded_Model_Training_Report(3).pdf` (5 pages).
- Notebook: `ML_Model_Training(8).ipynb`.

## Data and feature design
- 38 raw quarterly observations (2017 Q1–2026 Q2); 34 usable supervised rows.
- Ten features covering current/lagged EBITDA, two-quarter EBITDA rolling average, current/lagged USD-INR, current/lagged monthly oil benchmark quarterly mean, two-quarter oil rolling average, CPI and WPI.
- The oil benchmark is a proxy and must not be represented as IndiGo's actual ATF cost without source confirmation.

## Chronological training design
| Set | Rows | Share |
|---|---:|---:|
| Train | 20 | 60% |
| Validation | 7 | 20% |
| Test | 7 | 20% |

No random shuffling. Model selection is based on validation MAE; the test partition is reserved for final evaluation. Linear-model scaling is fitted within training-only pipelines.

## Candidate models and selected approach
Nine approaches are documented: Seasonal Naive, Historical Mean, Ridge, Lasso, Elastic Net, Random Forest, Gradient Boosting, XGBoost (optional) and ETS.

Seasonal Naive is selected with validation MAE 7.470, RMSE 8.187 and MASE 0.448. Its saved test metrics are MAE 3.948, RMSE 4.714 and MASE 0.237. Historical Mean test metrics are MAE 12.948, RMSE 14.347 and MASE 0.777.

The notebook records a next-quarter point forecast of 29.93 EBITDA Margin units. This is conditional on the latest row's inputs being available at the forecast cutoff and is not a confidence interval or guarantee.

## Reproducibility and risk controls
1. Notebook expects `EDA ANALYSIS.xlsx`, worksheet `Sheet1`, with the monthly oil benchmark quarterly-mean field.
2. Record and pin the exact workbook version/hash and software environment for a clean rerun.
3. Confirm that current-quarter EBITDA and macro inputs were published by the forecast cutoff; otherwise lag or forecast them separately.
4. Preserve the distinction between the submitted D4 point forecast (29.93) and the separate D5 corrected forecast; do not rewrite the D4 historical output.
5. Treat the small-sample model ranking as exploratory and extend evaluation with rolling-origin backtesting.
6. Automated refresh, API deployment, monitoring and dashboard integration are outside the scope of this D4 notebook.

## Exit gate
D4 is closed as a completed modelling deliverable. The reproducibility, data-vintage and forecast-timing controls above remain handoff requirements for subsequent deployment.
