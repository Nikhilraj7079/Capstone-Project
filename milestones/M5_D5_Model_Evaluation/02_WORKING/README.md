# M5 — Working Files

## Executed D5 evaluation notebook

- **Source file:** `capstone (7)(1).ipynb` — uploaded in the current project conversation.
- **Selected model:** SARIMAXX(0,1,1)(1,0,0,4) implementation (no exogenous regressors; equivalent to SARIMAX).
- **Selection method:** Lowest walk-forward MAE among SARIMAX-based candidates (without exogenous regressors) with all validation folds successful.
- **Validation folds:** 18 successful, 0 failed.
- **Walk-forward MAE:** 8.307 pp.
- **Walk-forward RMSE:** 10.986 pp.
- **Seasonal Naive benchmark:** MAE 8.611 pp; RMSE 14.159 pp.
- **2026 Q3 point forecast:** 24.986%.

## Interpretation

The selected specification is fitted through statsmodels' SARIMAX class without exogenous regressors; statistically, this is a SARIMA model in this executed notebook. Seasonal Naive is a benchmark only. The model selection and metrics differ from the earlier D5 memorandum, which recorded a Seasonal Naive result. Preserve the earlier memorandum as a separate historical artifact and do not merge its scores with this notebook's walk-forward metrics.

## Forecast and diagnostics

The notebook refits SARIMAXX(0,1,1)(1,0,0,4) implementation (no exogenous regressors; equivalent to SARIMAX) on all 38 quarterly observations and generates an eight-quarter forecast. The 2026 Q3 forecast is 24.986%, with an 80% interval of 7.931%–42.042% and a 95% interval of −1.098%–51.071%.

Residual diagnostics: Ljung–Box tests do not detect significant autocorrelation at the reported lags; Jarque–Bera rejects residual normality (p=0.007); ARCH testing indicates potential time-varying variance (p=0.0017). Forecast stability check passed.

## Notebook access

The uploaded notebook is available as a conversation attachment. A permanent repository-hosted notebook link is not yet available because the GitHub file-content integration available in this session cannot transfer the binary notebook attachment directly. Do not treat a guessed repository path as a working link.
