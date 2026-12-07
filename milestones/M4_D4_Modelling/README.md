# M4 / D4 — Model Training and Forecasting

**Status: COMPLETED — D3 EDA handoff dataset and executed notebook added as M4 input evidence.**

## Scope
Train and compare forecasting approaches for IndiGo's next-quarter **EBITDA Margin**. The target is `Target_Next_Q_EBITDA`, created by shifting EBITDA Margin forward by one quarter. PAT Margin is not the target in this assignment.

## Latest D4 artifacts
- **Expanded report:** `ANCP_T##_D4_Expanded_Model_Training_Report(3).pdf`.
- **Updated training notebook:** `ML_Model_Training(8).ipynb`.
- **D3 EDA workbook:** `EDA ANALYSIS(8).xlsx` (received and verified; binary workbook remains a conversation attachment, not a GitHub upload).
- **Refreshed executed D3 EDA notebook:** `ANCP_T##_D3_EDA_New_Dataset_EXECUTED_UPDATED.ipynb` (input path corrected to `EDA ANALYSIS(8).xlsx`, successfully executed; refreshed notebook is available as a conversation download, not a GitHub binary upload).
- A refreshed copy of the EDA notebook was created and executed successfully against `EDA ANALYSIS(8).xlsx` with zero cell execution errors. The refreshed notebook and workbook remain conversation files; only the handoff record, dataset profile and integrity fingerprints are committed to GitHub.

## D3 dataset handoff — added 7-Dec-2026
The workbook `EDA ANALYSIS(8).xlsx`, worksheet `Sheet1`, contains 38 quarterly observations and 9 columns: Year, calendar quarter, PAT Margin, EBITDA Margin, USD/INR quarterly mean, CPI inflation quarterly mean, WPI inflation quarterly mean, daily oil benchmark quarterly mean and monthly oil benchmark quarterly mean.

| Data check | Result |
|---|---:|
| Raw workbook shape | 38 rows × 9 columns |
| EDA analysis panel | 38 rows × 8 columns (PAT Margin excluded from EDA outcome panel) |
| Coverage | 2017 Q1–2026 Q2 |
| Missing cells in workbook | 0 |
| Exact duplicate rows | 0 |
| Duplicate year-quarter keys | 0 |
| EBITDA Margin observations | 38 |
| EBITDA Margin mean | 12.306% |
| EBITDA Margin median | 15.000% |
| EBITDA Margin standard deviation | 14.255 pp |
| EBITDA Margin range | −36.667% to 29.933% |

The EDA notebook focuses on EBITDA Margin and USD/INR, CPI, WPI, and both supplied oil benchmark proxies. It records five exploratory hypotheses, descriptive/distribution analysis, time trends, Spearman associations, calendar-quarter comparison, insight log, modelling implications and limitations. It explicitly warns that the oil benchmark identity/units are unspecified and associations do not establish causality.

**Data lineage note:** This is the new D3 EDA handoff supplied for M4. It supersedes the previous workbook reference `EDA ANALYSIS(5).xlsx` for this handoff. The EDA notebook uses an eight-column EBITDA-focused analysis panel, while the original workbook retains the PAT Margin column as a source field. The D4 model notebook's own input schema and feature engineering remain governed by its training code; do not assume every EDA column is a D4 model feature.

## Dataset and feature engineering in D4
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
- **D4 notebook point forecast:** 29.93 EBITDA Margin units. This is the D4 submission output; D5 separately records a corrected seasonal-alignment forecast of 26.11% for 2026 Q3. Preserve this version history.

## Reproducibility and handoff controls
- D3 EDA source workbook SHA-256: `0c2a79065faaee48cec6393f79ff330a98a9eb20c1add3e87e8a45dd7e1c0f46`.
- D3 EDA executed notebook SHA-256: `a9df89c7f7a5653005a73f24d34286b4d0199f45e850405441ed1ed3aaad12bb`.
- Record and pin the D4 training notebook's exact input workbook hash/version and software environment for a clean rerun.
- Confirm current-quarter EBITDA and macro inputs were published by the forecast cutoff; otherwise lag or forecast them separately.
- Small sample size limits model reliability; use chronological validation and rolling-origin backtesting.

## Folder map
- `01_INPUTS/` — D3 EDA handoff metadata and data lineage note. Original XLSX/IPYNB attachments are not binary files in the repository.
- `02_WORKING/` — D4 training notebook and code.
- `03_DELIVERABLES/` — formal D4 report.
- `04_EVIDENCE/` — experiment log, environment and run instructions.
- `experiments/`, `src/`, `tests/` — structured modelling pipeline; legacy PAT-margin records remain separate.

## Exit status
D4 remains **Completed**. The new D3 EDA files are now recorded as explicit input evidence for the module; workbook pinning, clean-run reproducibility and forecast-origin availability remain ongoing governance controls.
