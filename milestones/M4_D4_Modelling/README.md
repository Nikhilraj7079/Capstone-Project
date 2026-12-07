# M4 / D4 — Model Training and Forecasting

**Status: COMPLETED.** This module documents the executed IndiGo EBITDA Margin modelling notebook supplied as `capstone (7)(1).ipynb`.

## Scope
Forecast IndiGo's EBITDA Margin using quarterly historical observations and evaluate seasonal time-series approaches. The notebook uses 38 quarterly observations from 2017 Q1 to 2026 Q2.

## Model selected in the executed notebook

**Selected implementation: SARIMAX class without exogenous regressors (equivalent to SARIMA)X(0,1,1)(1,0,0,4) implementation (no exogenous regressors; equivalent to SARIMAX).**

The model was selected from seven SARIMAX specifications using expanding-window, one-quarter-ahead walk-forward validation. The selection criterion was the lowest MAE among candidates with successful validation folds.

| Validation measure | Selected SARIMAX | Seasonal Naive benchmark |
|---|---:|---:|
| Walk-forward MAE | **8.307 pp** | 8.611 pp |
| Walk-forward RMSE | **10.986 pp** | 14.159 pp |
| Successful folds | 18 | 18 |
| Failed folds | 0 | 0 |

The selected SARIMAX outperformed the Seasonal Naive benchmark on both reported walk-forward metrics.

## Selected model specification

| Parameter | Value |
|---|---|
| Model | SARIMAXX(0,1,1)(1,0,0,4) implementation (no exogenous regressors; equivalent to SARIMAX) |
| Non-seasonal order | (0, 1, 1) |
| Seasonal order | (1, 0, 0, 4) |
| AIC | 271.266 |
| BIC | 275.756 |
| Optimizer converged | Yes |
| Historical observations used for final fit | 38 |

## Forecast output

The executed notebook refits the selected SARIMAX implementation (without exogenous regressors) on all 38 historical observations and generates an eight-quarter forecast.

| Quarter | Forecast EBITDA Margin |
|---|---:|
| 2026 Q3 | **24.986%** |
| 2026 Q4 | 24.826% |
| 2027 Q1 | 23.162% |
| 2027 Q2 | 25.147% |
| 2027 Q3 | 24.577% |
| 2027 Q4 | 24.542% |
| 2028 Q1 | 24.173% |
| 2028 Q2 | 24.613% |

For 2026 Q3, the notebook reports an 80% interval of **7.931%–42.042%** and a 95% interval of **−1.098%–51.071%**. These are model-generated forecast intervals and are distinct from the empirical risk buffer described in the earlier D5 memorandum.

## Model diagnostics and limitations

- Ljung–Box tests did not detect significant residual autocorrelation at the reported lags (p-values 0.9257 and 0.7314).
- Jarque–Bera p-value was 0.007; residual normality was rejected at the 5% level.
- ARCH test p-value was 0.0017, indicating potential time-varying residual variance.
- The final model converged, and the forecast stability check passed.
- The historical regression coefficients for Brent and USD/INR are conditional associations, not causal effects.
- The dataset is small (38 quarterly observations); model performance should be monitored as new quarters become available.

## Important distinction from earlier D4/D5 records

An earlier D4 training record and D5 memorandum reported a Seasonal Naive result and a 26.11% 2026 Q3 forecast. Those figures belong to a different model run and should not be presented as the outputs of this uploaded notebook. This executed notebook selects SARIMAX and forecasts 24.986% for 2026 Q3. Keep the source/version attached to every reported metric.

## Related files

- Executed modelling notebook: `capstone (7)(1).ipynb` — uploaded source file. A permanent GitHub notebook link is to be added once the binary notebook is committed.
- D3 EDA handoff: [D3 EDA handoff](../M4_D4_Modelling/01_INPUTS/D3_EDA_HANDOFF.md).

## Completion

D4 modelling documentation is aligned to the uploaded notebook's actual selection, validation metrics, model specification, diagnostics and forecast outputs.
