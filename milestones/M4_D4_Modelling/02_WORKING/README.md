# M4 — Working Files

## Executed modelling notebook supplied for D4/D5

- **Source file:** `capstone (7)(1).ipynb` — uploaded in the current project conversation.
- **Selected model:** SARIMAXX(0,1,1)(1,0,0,4) implementation (no exogenous regressors; equivalent to SARIMAX).
- **Validation:** expanding-window, one-quarter-ahead walk-forward validation; 18 successful folds and zero failed folds.
- **Walk-forward MAE:** 8.307 percentage points.
- **Walk-forward RMSE:** 10.986 percentage points.
- **Seasonal Naive benchmark:** MAE 8.611 pp; RMSE 14.159 pp.
- **2026 Q3 point forecast:** 24.986%.

The notebook was inspected from its executed outputs. The code selects SARIMAX using the lowest MAE among candidates with successful validation folds. Seasonal Naive is the benchmark, not the selected model in this run.

## Important source/version note

This is a separate executed modelling run from the earlier D4 training notebook and the earlier D5 decision memorandum. Do not combine the old Seasonal Naive metrics (7.47 pp validation MAE / 3.95 pp holdout MAE) or the old 26.11% 2026 Q3 forecast with this notebook's SARIMAX results.

## Other D4 evidence

- D3 EDA handoff: [D3 EDA handoff](../01_INPUTS/D3_EDA_HANDOFF.md).
- D4 report index: [03_DELIVERABLES](../03_DELIVERABLES/README.md).
- Structured legacy pipeline files remain separate from this executed SARIMAX experiment.

## Notebook access

The uploaded notebook is available as a conversation attachment. A permanent repository-hosted notebook link is not yet available because the GitHub file-content integration available in this session cannot transfer the binary notebook attachment directly. Do not treat a guessed repository path as a working link.
