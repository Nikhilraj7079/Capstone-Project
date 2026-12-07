# M5 / D5 — Model Evaluation: Evaluation Record

**Status: COMPLETED WITH DOCUMENTED LIMITATIONS**  
**Source:** `ANCP_Team-K_D5_v1.pdf`, Executive Decision Memorandum, 15-Nov-2026.

## 1. Objective and decision
Evaluate temporal generalisation for IndiGo's next-quarter EBITDA Margin, audit leakage risks, compare nine candidate models on a locked chronological holdout, and assess the business cost of forecast errors.

**Selected approach:** Seasonal Naive (same quarter one year earlier) as the primary one-quarter-ahead benchmark. ETS and Gradient Boosting are secondary cross-checks.

## 2. Dataset and split
- 38 raw quarters: 2017 Q1–2026 Q2.
- 34 usable supervised rows after target and lag/rolling feature construction.
- Chronological split: 20 train / 7 validation / 7 test; no random shuffling.
- Locked test block: 2024 Q3–2026 Q1 (seven quarters).
- Forecast target: next-quarter EBITDA Margin.

## 3. Leakage audit
| Check | Result | Evidence described in memo |
|---|---|---|
| Chronological split / no shuffling | PASS | Sorted by Year and Quarter; sequential 20/7/7 split |
| Causal feature and target alignment | PASS | Target shift(-1); lags shift(1); rolling(2); Seasonal Naive shift(3) |
| Scaler isolation | PASS | StandardScaler inside Pipeline, fitted on X_train only |
| MASE denominator | PASS | Calculated from y_train only (about 16.67 pp) |
| Holdout selection discipline | PASS | Winner selected on validation MAE before test scoring |
| Foundation-model / LLM memorisation | N/A | No foundation model used |
| Forecast-origin publication cutoff | PASS, conditional | Current-quarter EBITDA and macro means must be final at forecast time |

No leakage checklist item failed. The forecast-origin item is conditional on FP&A enforcing the reporting calendar.

## 4. Model metrics
All values are EBITDA-margin percentage points; holdout N = 7.

| Model | Validation MAE | Test MAE | Test RMSE | Test MASE |
|---|---:|---:|---:|---:|
| Seasonal Naive (selected) | 7.47 | 3.95 | 4.71 | 0.24 |
| Historical Mean | 13.79 | 12.95 | 14.35 | 0.78 |
| ETS (additive trend) | 19.37 | 6.61 | 6.97 | 0.40 |
| Gradient Boosting (d=1) | 15.97 | 7.25 | 7.87 | 0.44 |
| XGBoost (d=1) | 16.29 | 7.87 | 8.63 | 0.47 |
| Random Forest (d=2) | 20.11 | 7.87 | 8.73 | 0.47 |
| Elastic Net | 38.33 | 20.58 | 22.39 | 1.23 |
| Ridge | 39.40 | 23.30 | 25.24 | 1.40 |
| Lasso | 48.86 | 25.88 | 27.92 | 1.55 |

Seasonal Naive has the lowest validation MAE and test MAE. Its confidence interval overlaps those of ETS and Gradient Boosting; with seven test observations, the ranking is provisional.

## 5. Forecast and uncertainty
- 2026 Q3 point forecast: **26.1% EBITDA Margin** (26.11% under the shift(3) rule).
- 95% empirical band: **±9.24 percentage points**, i.e. **16.9%–35.4%**.
- The earlier 29.93% draft was an alignment error; it equals the 2025 Q1 actual rather than the same-quarter-prior-year value.

This is a historical forecast for 2026 Q3, not a live/current forecast. The empirical band is a risk buffer, not a model-native prediction interval.

## 6. Business cost and error asymmetry
The memo estimates quarterly revenue of ₹18,000–20,000 crore, so one margin point is approximately ₹180–200 crore. The selected model's 3.95 pp test MAE corresponds to roughly ₹710–790 crore average quarterly cash-flow variance; a 7.9 pp miss corresponds to about ₹1,400–1,580 crore.

Over-prediction example: 2024 Q4 forecast 18.83% versus actual 10.95% (+7.88 pp), rated critical due to potential delayed hedging, over-commitment, liquidity and covenant risks.

Under-prediction example: 2025 Q4 forecast 10.95% versus actual 18.59% (-7.64 pp), rated moderate due to potential over-hedging, idle cash and premature discounting.

## 7. Robustness findings
- Seasonal Naive MAE is 2.42 pp on five stable high-margin quarters and 7.76 pp on two Q4 quarters.
- The 2020 Q4 outlier (-201% margin) is identified as a problem for linear-model intercepts and extrapolation.
- Seasonal Naive and ETS are insensitive to ±10% USD/INR or crude shocks (0.00 pp forecast change); they cannot support macro what-if analysis.
- A +5% USD/INR shock moves Ridge and Lasso forecasts 4.2–5.8 pp lower.
- Results are sensitive to daily versus monthly oil feature schema.

## 8. Limitations and handoff
Small sample, proxy crude input, point-in-time availability dependency, COVID-sensitive MASE denominator and static Excel pipeline are documented. Before production, pin the exact source workbook and hash, reproduce in a controlled environment, validate publication cut-offs, automate schema/data checks and conduct rolling-origin retraining/backtesting.
