# M4 / D4 — Model Training and Evaluation Record

**Status: COMPLETED — latest report and notebook received 7-Dec-2026.**  
**Target:** One-quarter-ahead IndiGo EBITDA Margin.

## 1. Latest source artifacts
- Report: `ANCP_T##_D4_Expanded_Model_Training_Report(3).pdf` (5 pages).
- Notebook: `ML_Model_Training(8).ipynb`.
These are the latest files supplied for D4. Earlier D4 versions are retained as historical versions.

## 2. Business question and target
Can IndiGo's next-quarter EBITDA Margin be estimated using recent EBITDA performance and the quarterly macroeconomic indicators? The notebook creates `Target_Next_Q_EBITDA` by shifting EBITDA Margin forward one quarter. PAT Margin is not the modelling target.

## 3. Dataset and features
- 38 quarterly observations, 2017 Q1–2026 Q2.
- 34 usable supervised rows after target/lag/rolling calculations.
- Ten features: current EBITDA Margin; EBITDA lag 1; two-quarter EBITDA rolling average; current and lagged USD/INR; current and lagged monthly oil benchmark quarterly mean; two-quarter oil rolling average; CPI quarterly mean; WPI quarterly mean.
- Oil benchmark is a proxy, not a verified measure of IndiGo's actual ATF purchase cost.

## 4. Chronological split
| Partition | Rows | Share |
|---|---:|---:|
| Training | 20 | 60% |
| Validation | 7 | 20% |
| Test | 7 | 20% |

Rows are not shuffled. Validation MAE is used for model selection; the final test block is held out. Scaling for Ridge, Lasso and Elastic Net is fitted inside pipelines using training data only.

## 5. Models compared
Seasonal Naive, Historical Mean, Ridge, Lasso, Elastic Net, Random Forest, Gradient Boosting, XGBoost (optional) and ETS.

## 6. Validation results
| Model | MAE | RMSE | MASE |
|---|---:|---:|---:|
| Seasonal Naive | 7.470 | 8.187 | 0.448 |
| Historical Mean | 13.789 | 14.915 | 0.827 |
| Gradient Boosting | 15.970 | 17.145 | 0.958 |
| XGBoost | 16.286 | 17.383 | 0.977 |
| ETS | 19.370 | 20.358 | 1.162 |
| Random Forest | 20.114 | 21.327 | 1.206 |
| Elastic Net | 38.326 | 41.097 | 2.299 |
| Ridge | 39.398 | 42.238 | 2.363 |
| Lasso | 48.858 | 52.470 | 2.930 |

Seasonal Naive ranks first on validation and is selected.

## 7. Held-out test results
| Model | Test MAE | Test RMSE | Test MASE |
|---|---:|---:|---:|
| Seasonal Naive | 3.948 | 4.714 | 0.237 |
| Historical Mean | 12.948 | 14.347 | 0.777 |

The report also reconstructs test metrics for the other charted candidates from chart-generation code. Those reconstructed values are not the same as a verbatim saved notebook test-results table and must retain that qualification.

## 8. Forecast and interpretation
The updated notebook records Seasonal Naive as selected and outputs a next-quarter point forecast of **29.93 EBITDA Margin units**. This is not a guaranteed outcome or a confidence interval. Its validity depends on the latest quarter's EBITDA and macro inputs being available at the forecast cutoff.

The report cautions that the sample is small, the oil series is only a proxy, macroeconomic association does not establish causality, and additional rolling-origin validation is needed.

## 9. Reproducibility and downstream controls
- Expected input: `EDA ANALYSIS.xlsx`, worksheet `Sheet1`, with the monthly oil benchmark quarterly-mean column.
- Pin the exact workbook version/hash and package environment before claiming a clean reproduction.
- Check that forecast features were genuinely available at the stated forecast cutoff.
- Preserve the distinction between the D4 report's 29.93 output and any later D5 correction; do not overwrite historical milestone evidence.
- Automated data refresh, API serving, monitoring and dashboard integration are outside this notebook's scope and belong to downstream deployment work.

## 10. Legacy experiment separation
Earlier structured M4 PAT-margin experiment records are historical evidence only. They must not be combined with or quoted as results for this EBITDA-margin assignment.
