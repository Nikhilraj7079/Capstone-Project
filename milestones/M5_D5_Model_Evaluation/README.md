# M5 / D5 — Model Evaluation and Validation

**Status: COMPLETED.** This README is aligned to the executed notebook `capstone (7)(1).ipynb`. Its selected model is SARIMAX, not Seasonal Naive.

## 1. Evaluation design

| Item | Executed notebook result |
|---|---|
| Target | IndiGo EBITDA Margin |
| Historical observations | 38 quarterly observations |
| Coverage | 2017 Q1–2026 Q2 |
| Validation design | Expanding-window walk-forward |
| Forecast horizon per fold | One quarter ahead |
| Initial training observations | 20 |
| Successful folds | 18 |
| Failed folds | 0 |
| Candidate SARIMAX specifications | 7 |

This notebook's validation design is not the separate 20/7/7 train-validation-test split described in the earlier D5 memorandum. Do not combine metrics from those different experiments.

## 2. Selected model

**Selected implementation: SARIMAX class without exogenous regressors (equivalent to SARIMA)X(0,1,1)(1,0,0,4) implementation (no exogenous regressors; equivalent to SARIMAX).**

The selection rule is the lowest walk-forward MAE among model specifications that completed all validation folds successfully.

| Model | Walk-forward MAE (pp) | Walk-forward RMSE (pp) |
|---|---:|---:|
| **SARIMAXX(0,1,1)(1,0,0,4) implementation (no exogenous regressors; equivalent to SARIMAX) — selected** | **8.307** | **10.986** |
| SARIMAX(1,1,2)(1,0,1,4) | 9.167 | 11.036 |
| SARIMAX(2,1,1)(1,0,0,4) | 9.853 | 13.559 |
| SARIMAX(1,0,1)(1,0,1,4) | 11.522 | 13.456 |
| SARIMAX(1,0,1)(1,0,0,4) | 11.861 | 14.131 |
| SARIMAX(1,1,1)(1,1,1,4) | 39.063 | 122.539 |
| SARIMAX(0,1,2)(0,1,2,4) | 3,008,763,667.875 | 12,765,098,134.097 |

The last specification completed all folds but produced extremely large errors; it is not competitive. The selected model had 18 successful folds and no failed folds.

## 3. Benchmark comparison

| Model | Walk-forward MAE (pp) | Walk-forward RMSE (pp) |
|---|---:|---:|
| **Selected SARIMAX** | **8.307** | **10.986** |
| Seasonal Naive | 8.611 | 14.159 |

The selected SARIMAX outperformed Seasonal Naive on both MAE and RMSE in this notebook's walk-forward comparison. Seasonal Naive is a benchmark only; it is not the selected model in this run.

## 4. Forecast result

After selection, SARIMAXX(0,1,1)(1,0,0,4) implementation (no exogenous regressors; equivalent to SARIMAX) was refitted using all 38 historical observations. The notebook generated an eight-quarter forecast.

| Quarter | Forecast EBITDA Margin |
|---|---:|
| **2026 Q3** | **24.986%** |
| 2026 Q4 | 24.826% |
| 2027 Q1 | 23.162% |
| 2027 Q2 | 25.147% |
| 2027 Q3 | 24.577% |
| 2027 Q4 | 24.542% |
| 2028 Q1 | 24.173% |
| 2028 Q2 | 24.613% |

2026 Q3 forecast intervals:
- 80% interval: **7.931%–42.042%**
- 95% interval: **−1.098%–51.071%**

These are SARIMAX implementation (without exogenous regressors)-generated forecast intervals. They should not be confused with the earlier D5 memorandum's empirical risk buffer of 16.9%–35.4%.

## 5. Final model audit

| Diagnostic | Notebook output | Interpretation |
|---|---:|---|
| Optimizer convergence | True | Model fitting converged |
| Ljung–Box p-value, lag 4 | 0.9257 | No significant residual autocorrelation detected |
| Ljung–Box p-value, lag 8 | 0.7314 | No significant residual autocorrelation detected |
| Jarque–Bera p-value | 0.0070 | Residual normality rejected at 5% |
| ARCH LM p-value | 0.0017 | Potential time-varying residual variance |
| Forecast stability | PASS | Stability checks passed |

The diagnostics do not prove that the model will forecast accurately. The non-normal residuals and potential heteroscedasticity should be treated as model-risk considerations.

## 6. Macro sensitivity analysis

The notebook includes an illustrative Brent crude and USD/INR sensitivity matrix. The fitted historical regression has R-squared **0.1811**. The coefficients represent conditional historical associations, not causal effects. The sensitivity analysis is not a separately validated causal forecast.

| Scenario | Stressed EBITDA Margin |
|---|---:|
| Best-case scenario in notebook | 28.56% |
| Baseline average SARIMAX forecast | 24.50% |
| Worst-case scenario in notebook | 20.45% |

## 7. Reconciliation with the earlier D5 memorandum

The earlier D5 memorandum selected Seasonal Naive and reported 7.47 pp validation MAE, 3.95 pp holdout MAE, 4.71 pp holdout RMSE, 0.24 MASE and a 26.11% 2026 Q3 forecast. Those results belong to that earlier evaluation artifact.

The newly uploaded executed notebook is a separate model run. It selects SARIMAXX(0,1,1)(1,0,0,4) implementation (no exogenous regressors; equivalent to SARIMAX), reports walk-forward MAE 8.307 pp and RMSE 10.986 pp, and forecasts 24.986% for 2026 Q3. **For this README and the linked notebook, the executed notebook's SARIMAX results are the governing results.** Preserve the earlier memorandum as historical evidence; do not blend its metrics with this run.

## 8. Limitations

- The historical dataset contains only 38 quarterly observations.
- Expanding-window validation contains 18 one-quarter-ahead folds; future performance may differ.
- Residual normality was rejected and ARCH testing indicates potential time-varying variance.
- Macro regression and sensitivity outputs show association and illustrative scenarios, not causal effects.
- The crude benchmark is a proxy and is not confirmed as IndiGo's actual ATF landed cost.
- The model should be monitored and re-evaluated as new quarterly observations become available.

## 9. Working notebook and supporting outputs

The uploaded source notebook is `capstone (7)(1).ipynb`. The permanent GitHub notebook link is pending binary-file commit; the README should link to the committed notebook once available.

The notebook exports SARIMAX implementation (without exogenous regressors) comparisons, walk-forward fold details, eight-quarter forecast, stability diagnostics, residual diagnostics and macro stress-test outputs.

## 10. Completion

D5 evaluation documentation is aligned to the executed notebook's SARIMAX selection and outputs. Seasonal Naive remains a comparator, not the selected model in this experiment.
