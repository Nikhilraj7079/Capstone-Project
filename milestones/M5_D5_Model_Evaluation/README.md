# M5 / D5 — Model Evaluation & Validation

**Status: COMPLETED WITH DOCUMENTED LIMITATIONS.** The four-page executive decision memorandum `ANCP_Team-K_D5_v1.pdf` (dated 15-Nov-2026; repo tag `d5-v1`) is the source of truth for this D5 milestone summary. It evaluates next-quarter IndiGo EBITDA Margin and selects Seasonal Naive as the primary one-quarter-ahead benchmark. The seven-quarter test sample is small, so model rankings remain provisional.

## 1. D5 deliverable and evaluation scope

| Item | Details |
|---|---|
| Deliverable | `ANCP_Team-K_D5_v1.pdf` |
| Report date | 15 November 2026 |
| Target | Next-quarter EBITDA Margin (`Target_Next_Q_EBITDA`) |
| Raw data | 38 quarterly observations, 2017 Q1–2026 Q2 |
| Supervised sample | 34 usable rows |
| Split | 20 train / 7 validation / 7 test, chronological |
| Locked holdout | 2024 Q3–2026 Q1 (7 quarters) |
| Candidates | 9 models |
| Selected model | Seasonal Naive (same quarter one year earlier) |

The memo identifies `ML_Model_Training.ipynb` as the evaluation evidence and references repository tag `d5-v1`. The exact source workbook `EDA ANALYSIS.xlsx` and its hash/version are not pinned in the memorandum; clean reproduction remains conditional on obtaining the matching input.

## 2. Executive decision and forecast

**Decision:** Adopt Seasonal Naive as the primary one-quarter-ahead EBITDA-margin benchmark. Use ETS and Gradient Boosting only as secondary cross-checks.

- Validation MAE: **7.47 percentage points**.
- Test MAE: **3.95 pp**.
- Test RMSE: **4.71 pp**.
- Test MASE: **0.24**.
- Forecast for 2026 Q3: **26.1% EBITDA Margin**.
- 95% empirical forecast band: **±9.24 pp**, or **16.9%–35.4%**.

The memorandum's footnote explains that shift(3) Seasonal Naive repeats the 2025 Q3 actual of 26.11%. It explicitly identifies the earlier 29.93% draft as an alignment error (that value equals the 2025 Q1 actual). The 26.1% figure is a historical D5 forecast for 2026 Q3, not a live/current forecast.

## 3. Chronological validation and leakage controls

The modelling table contains 34 usable observations from the 38-quarter history. Rows are sorted by Year and Quarter and split sequentially: first 20 training rows, next 7 validation rows, final 7 test rows. No random shuffling or random k-fold validation is used.

The memorandum's leakage checklist records:
- Chronological split and no shuffling — **PASS**.
- Causal feature/target alignment: target shift(-1), predictor lags shift(1), rolling(2), and Seasonal Naive shift(3) — **PASS**.
- StandardScaler isolated inside a scikit-learn Pipeline and fitted on training data only — **PASS**.
- MASE denominator computed from training targets only (approximately 16.67 pp) — **PASS**.
- Winner selected on validation MAE before the test set is scored — **PASS**.
- Foundation-model / LLM memorisation — **N/A**.
- Forecast-origin publication cutoff — **PASS, conditional**: current-quarter EBITDA and macro means must be final at forecast time; otherwise predictors must be lagged to t-1.

## 4. Model comparison

All errors are EBITDA-margin percentage points. Holdout N = 7.

| Model | Validation MAE | Test MAE | Test RMSE | Test MASE |
|---|---:|---:|---:|---:|
| **Seasonal Naive (selected)** | **7.47** | **3.95** | **4.71** | **0.24** |
| Historical Mean | 13.79 | 12.95 | 14.35 | 0.78 |
| ETS (additive trend) | 19.37 | 6.61 | 6.97 | 0.40 |
| Gradient Boosting (d=1) | 15.97 | 7.25 | 7.87 | 0.44 |
| XGBoost (d=1) | 16.29 | 7.87 | 8.63 | 0.47 |
| Random Forest (d=2) | 20.11 | 7.87 | 8.73 | 0.47 |
| Elastic Net | 38.33 | 20.58 | 22.39 | 1.23 |
| Ridge | 39.40 | 23.30 | 25.24 | 1.40 |
| Lasso | 48.86 | 25.88 | 27.92 | 1.55 |

The memo reports Seasonal Naive's test MAE as about 3.3 times lower than Historical Mean. Its confidence interval overlaps those of ETS and Gradient Boosting, so its advantage over those two is not statistically conclusive. Confidence intervals for some model rows are reconstructed from notebook output and explicitly footnoted in the report.

## 5. Business cost of forecast errors

The memorandum estimates quarterly revenue at approximately ₹18,000–20,000 crore; therefore, one EBITDA-margin percentage point corresponds to roughly ₹180–200 crore. Seasonal Naive's 3.95 pp test MAE translates to an estimated ₹710–790 crore average quarterly cash-flow variance. A 7.9 pp miss is approximately ₹1,400–1,580 crore.

The report distinguishes asymmetric error consequences:
- **False positive / over-prediction:** 2024 Q4 forecast 18.83% versus actual 10.95% (+7.88 pp). Possible consequences include delayed fuel/FX hedging, over-committed capacity, liquidity strain, emergency credit and covenant pressure. Rated critical.
- **False negative / under-prediction:** 2025 Q4 forecast 10.95% versus actual 18.59% (-7.64 pp). Possible consequences include over-hedging, idle cash and premature discounting. Rated moderate.

The memo recommends using the upper side of the prediction band for liquidity and hedge-cover planning.

## 6. Error analysis and robustness

The report identifies Q4 inflections as a weakness for Seasonal Naive: MAE is 2.42 pp on five stable high-margin quarters but 7.76 pp on the two Q4 quarters. It also flags the 2020 Q4 outlier (-201% margin) in the 27-row refit window as a factor that pulls linear-model intercepts down and contributes to implausible negative extrapolations.

Under ±10% USD/INR or crude shocks, Seasonal Naive and ETS forecasts do not change (0.00 pp), meaning these models are insensitive to macro shocks. A +5% USD/INR shift moves Ridge and Lasso forecasts a further 4.2–5.8 pp lower. Results are also sensitive to the oil feature schema (daily versus monthly oil column).

## 7. Limitations and deployment implications

- Only seven test quarters are available; rankings are provisional and strong significance claims are not supported.
- Seasonal Naive has no elasticity to crude, USD/INR or inflation and must not be used alone for macro stress testing.
- The oil input is a global crude benchmark quarterly average, not IndiGo's actual ATF landed cost (taxes, cracks and hedges).
- The forecast is a point estimate; the ±9.24 pp empirical band is a risk buffer, not a native model interval.
- Forecast validity depends on current-quarter EBITDA and macro means being final at forecast time; otherwise re-index inputs to t-1.
- The MASE denominator may be influenced by COVID-era swings; interpret MAE/RMSE in percentage points alongside MASE.
- The pipeline uses a static Excel extract. Automated ingestion, schema validation and rolling-origin retraining are required before production.
- The exact source workbook hash/version and clean-run environment remain to be pinned.

## 8. Folder map

- [01_INPUTS](01_INPUTS/README.md) — input data contract and source lineage.
- [02_WORKING](02_WORKING/README.md) — notebook and code evidence index.
- [03_DELIVERABLES](03_DELIVERABLES/README.md) — submitted D5 memorandum.
- [04_EVIDENCE](04_EVIDENCE/README.md) — metrics, leakage audit, error analysis and forecast alignment.
- [05_REFERENCES](05_REFERENCES/README.md) — methods and references.

## 9. Exit status

D5 is **Completed with documented limitations** as an evaluation and validation deliverable. This does not certify production readiness. Source-workbook pinning, clean-run reproduction, point-in-time feature controls and rolling-origin evaluation remain important follow-up requirements for deployment.
