# M5 / D5 — Model Evaluation & Validation

**Status: COMPLETED.** This README reflects the executed D5 model-evaluation results and the decision recorded in the D5 memorandum. The selected model is Seasonal Naive for one-quarter-ahead EBITDA Margin forecasting.

## 1. D5 evaluation scope

| Item | Details |
|---|---|
| Target | Next-quarter EBITDA Margin (%) |
| Raw observations | 38 quarterly records, 2017 Q1–2026 Q2 |
| Usable supervised observations | 34 |
| Data split | 20 training / 7 validation / 7 test (chronological) |
| Locked holdout | 2024 Q3–2026 Q1 (7 quarters) |
| Models compared | 9 candidate and baseline approaches |
| Selected model | Seasonal Naive |

The evaluation uses chronological ordering without random shuffling. The validation set is used for model selection, and the final seven quarters are held out for out-of-sample evaluation.

## 2. Model decision

**Seasonal Naive was selected as the primary one-quarter-ahead benchmark** because it achieved the lowest validation MAE and the lowest reported holdout error in the executed comparison.

Seasonal Naive predicts the next quarter's EBITDA Margin by repeating the margin from the corresponding quarter in the previous year. It is transparent and performed strongly on this historical sample. However, it does not directly respond to changes in fuel prices, exchange rates or inflation.

ETS and Gradient Boosting were retained as secondary comparison models. They provide useful cross-checks but did not outperform Seasonal Naive on the reported holdout results.

## 3. Selected-model performance

The following are the selected Seasonal Naive metrics from the D5 evaluation output. Values are in EBITDA Margin percentage points, except MASE.

| Selected-model metric | Result |
|---|---:|
| Validation MAE | **7.47 percentage points** |
| Holdout test MAE | **3.95 percentage points** |
| Holdout test RMSE | **4.71 percentage points** |
| Holdout test MASE | **0.24** |

The underlying notebook values are approximately 7.470 for validation MAE, 3.948 for test MAE, 4.714 for test RMSE and 0.237 for test MASE. Rounded values are shown above for readability.

## 4. Forecast outcome

The D5 memorandum records a corrected **2026 Q3 EBITDA Margin point forecast of 26.11%**. This replaces the earlier D4 draft forecast of 29.93%, which the D5 memorandum identifies as a seasonal-alignment error.

The approximate **16.9%–35.4%** range (26.11% ±9.24 percentage points) is an empirical risk buffer based on observed forecast errors. It is **not** a model-generated confidence interval and does not guarantee the realised margin.

This is a historical D5 forecast for 2026 Q3, not a current live forecast.

## 5. Validation design and leakage controls

- Rows were sorted chronologically by year and quarter.
- The split was 20 training, 7 validation and 7 holdout test observations.
- Random shuffling and random k-fold validation were avoided to prevent future information leaking into earlier periods.
- Predictor lags and rolling features were aligned to use information available at the forecast origin.
- Seasonal Naive uses the corresponding quarter from the previous year.
- Model selection was based on validation MAE before the locked holdout was used for final evaluation.
- Scaling and the MASE reference scale were fitted using training data only, as recorded in the evaluation workflow.

## 6. Business interpretation

The holdout MAE of 3.95 percentage points means that the average absolute difference between the Seasonal Naive forecast and actual EBITDA Margin was approximately 3.95 percentage points across the seven test quarters.

For financial planning, an over-prediction may lead to excessive confidence in expected profitability, delayed cost-control action or insufficient liquidity buffers. An under-prediction may lead to unnecessarily conservative budgeting, excess cash buffers or missed operating opportunities. Forecasts should therefore be used as planning inputs alongside sensitivity analysis and management judgement.

## 7. Limitations

- The holdout contains only seven quarters; model rankings should be treated as provisional.
- Seasonal Naive is a historical benchmark and does not react to new crude-oil, USD/INR or inflation shocks.
- ETS and Gradient Boosting are secondary cross-checks, not the selected D5 model.
- The empirical forecast range is a risk buffer, not a model-native confidence interval.
- The oil benchmark is a proxy and should not be described as IndiGo's actual ATF landed cost.
- Results depend on correct forecast timing and availability of the underlying quarterly financial and macroeconomic data.
- Additional rolling-origin evaluation as new quarters become available would strengthen confidence in model stability.

## 8. Folder map

- [01_INPUTS](01_INPUTS/README.md) — input data contract and source lineage.
- [02_WORKING](02_WORKING/README.md) — notebook and code evidence index.
- [03_DELIVERABLES](03_DELIVERABLES/README.md) — submitted D5 memorandum.
- [04_EVIDENCE](04_EVIDENCE/README.md) — evaluation metrics, leakage audit and error analysis.
- [05_REFERENCES](05_REFERENCES/README.md) — methods and references.

## 9. Completion status

D5 is **Completed** as a model evaluation and validation milestone. Seasonal Naive is the selected benchmark, with ETS and Gradient Boosting retained as secondary comparisons. The results support a transparent historical benchmark, while the small holdout and lack of direct macroeconomic responsiveness should be considered when using the forecast for business decisions.
