# M6 / D6 — Deployment and Monitoring: Milestone Control

**Status: IN PROGRESS — D5 model card received and incorporated into the deployment contract; implementation acceptance remains pending.**

## 1. Deployment objective
Expose the D5-approved IndiGo next-quarter EBITDA Margin champion through an API and web interface, refresh approved market inputs, display data freshness and monitor data/model health.

## 2. Approved model card contract
Source: **Model Card: IndiGo Next-Quarter EBITDA Margin Forecaster**, November 2026, model tag `d5-v1`, dataset version `data-v1.0`.

- Champion: Seasonal Naive benchmark (`best_ebitda_model.pkl`).
- Forecast rule: next quarter t+1 uses realised EBITDA Margin from t−3 (same fiscal quarter one year earlier).
- Scenario challengers: standardised L2 Ridge (alpha 10.0 as printed in the model card) and SARIMA(0,1,1)(1,0,0,4); these must remain distinct from the champion output.
- Evaluation: validation MAE 7.47 pp; holdout MAE 3.95 pp; RMSE 4.71 pp; MASE 0.24.
- Historical forecast: 2026 Q3 = 26.11%; empirical corridor 16.87%–35.35% (±9.24 pp), not a model-native confidence interval.
- Champion has zero response to ±10% crude/FX perturbations; macro stress scenarios require separate challenger analysis.

## 3. Intended-use controls
Support one-quarter-ahead EBITDA Margin benchmarking for FP&A, working-capital planning and treasury fuel/FX scenario discussions. Do not use the output as an equity-trading signal, automated ticket-pricing input, route-level profitability allocator, multi-year valuation or competitor-airline forecast.

## 4. Data and forecast-time controls
- Model card reports 38 raw quarters (2017 Q1–2026 Q2), 34 supervised rows, chronological split 20 train / 7 validation / 7 locked holdout.
- Preserve exact fiscal-quarter alignment and t−3 seasonal lookup.
- Enforce finalised quarterly publication cutoffs before inference; log input vintage and forecast timestamp.
- Track source freshness and lineage for USD/INR, Brent proxy, CPI and WPI used in challenger scenarios.
- Treat Brent as a crude proxy rather than actual ATF landed cost; account for COVID structural break and the 2020 Q2 outlier.

## 5. Existing code/scaffold
`backend/`, `frontend/`, `src/connectors/`, `src/market_refresh.py`, `src/market_store.py`, and `docs/LIVE_DATA_INTEGRATION.md`.

These files establish a prototype scaffold and do not alone demonstrate a tested production prediction service.

## 6. Acceptance checklist
- [ ] Register and load D5 champion artefact with model/data version.
- [ ] Prove live prediction parity with D5 champion logic and seasonal quarter alignment.
- [ ] Keep Ridge/SARIMA scenario outputs separate and clearly labelled.
- [ ] Validate API schemas, forecast horizon and error handling.
- [ ] Reject stale, missing, unpublished or misaligned required inputs.
- [ ] Connect frontend and display forecast period, model tag, data vintage and empirical risk corridor.
- [ ] Keep API keys/secrets server-side and review deployment configuration.
- [ ] Log predictions and source/model versions.
- [ ] Test connector failures, data freshness, missingness, schema drift and monitoring alerts.
- [ ] Capture API/UI tests, deployment runbook and reproducible end-to-end demo.

## 7. Exit gate
Mark D6 complete only when the champion is integrated and tested end to end, feature/forecast parity and publication cutoffs are demonstrated, secure configuration is verified, and monitoring plus runbook/demo evidence is available.
