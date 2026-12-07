# M4 / D4 — Model Training: Milestone Control

**Status: COMPLETED — D3 EDA dataset and executed notebook incorporated into M4 input evidence.**

## Purpose and target
Train and compare forecasting baselines and candidate models for IndiGo's next-quarter EBITDA Margin. The notebook target is `Target_Next_Q_EBITDA`, created by shifting EBITDA Margin forward one quarter. PAT Margin is not the target.

## D3 EDA handoff files added
- Workbook: `01_INPUTS/EDA ANALYSIS(8).xlsx`, worksheet `Sheet1`.
- Refreshed executed EDA notebook: `ANCP_T##_D3_EDA_New_Dataset_EXECUTED_UPDATED.ipynb` (available as a conversation download; not committed as a GitHub binary).
- The notebook's source path was changed from the earlier `EDA ANALYSIS(5).xlsx` reference to `EDA ANALYSIS(8).xlsx`, then successfully executed against the supplied workbook with zero cell errors.

## Verified dataset profile
- 38 rows × 9 source columns; 38 quarterly observations from 2017 Q1 to 2026 Q2.
- No missing cells, exact duplicate rows or duplicate year-quarter keys.
- EDA analysis panel: 38 × 8, excluding PAT Margin from the EBITDA-focused outcome analysis.
- EBITDA Margin: mean 12.306%, median 15.000%, standard deviation 14.255 percentage points, minimum −36.667%, maximum 29.933%.
- Available indicators: USD/INR, CPI, WPI, daily oil benchmark quarterly mean and monthly oil benchmark quarterly mean.
- Oil benchmark identity/units are not specified in the workbook; treat as a proxy, not confirmed actual ATF cost.

## D4 modelling data and feature design
- 38 raw quarterly observations; 34 usable supervised rows after target shifting and lag/rolling features.
- Ten features: current EBITDA Margin, EBITDA lag 1, two-quarter EBITDA rolling average, current/lagged USD-INR, current/lagged monthly oil benchmark mean, two-quarter oil rolling average, CPI and WPI.
- Do not assume that the EDA's full source schema is identical to the D4 model feature matrix; the training notebook defines the actual feature set.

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

The D4 notebook records a next-quarter point forecast of 29.93 EBITDA Margin units. D5 separately documents the corrected 2026 Q3 seasonal-alignment forecast of 26.11%; preserve both values with their milestone context.

## File integrity and reproducibility
- Workbook SHA-256: `0c2a79065faaee48cec6393f79ff330a98a9eb20c1add3e87e8a45dd7e1c0f46`.
- Executed EDA notebook SHA-256: `2ef3fdd55450f9c9bdb6aef2727a7e6facd2a782662790c7542706e6b5dc157f`.
- Pin the D4 training notebook's own input workbook version/hash and software environment for exact reproduction.
- Confirm forecast-origin feature publication dates and avoid look-ahead leakage.

## Exit status
D4 is closed as a completed modelling deliverable. The D3 EDA handoff files are now included in the M4 inputs; retain data-vintage, feature-availability and clean-run controls for maintenance and future reproduction.
