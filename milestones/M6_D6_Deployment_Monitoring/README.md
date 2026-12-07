# M6 / D6 — Deployment and Monitoring

**Status: IN PROGRESS — model card incorporated; application integration and end-to-end acceptance remain subject to implementation evidence.**

## 1. Purpose
Operationalise the D5-evaluated IndiGo next-quarter EBITDA Margin forecaster through an API and user interface, with controlled data refresh, secure configuration, prediction logging and ongoing data/model monitoring.

## 2. D5-approved model contract

The D5 model card, **Model Card: IndiGo Next-Quarter EBITDA Margin Forecaster** (model tag `d5-v1`, November 2026), is the deployment reference for model identity, intended use, limitations and evaluation.

| Contract item | Deployment reference |
|---|---|
| Target | One-quarter-ahead quarterly EBITDA Margin (%) |
| Primary champion | Seasonal Naive benchmark (`best_ebitda_model.pkl`) |
| Champion logic | Forecast quarter t+1 using realised EBITDA Margin from t−3 (same fiscal quarter in the prior year) |
| Secondary scenario challengers | L2 Ridge Regression (standardised pipeline) and SARIMA(0,1,1)(1,0,0,4) for macro-elasticity scenarios |
| Model tag | `d5-v1` |
| Dataset version | `data-v1.0` (SHA-256 verified, as stated in the model card) |
| Validation MAE | 7.47 percentage points |
| Holdout test MAE | 3.95 percentage points |
| Holdout test RMSE | 4.71 percentage points |
| Holdout test MASE | 0.24 |
| Historical D5 forecast | 2026 Q3: 26.11% |
| Empirical error corridor | 16.87%–35.35% (±9.24 pp); risk buffer, not model-native confidence interval |

The model card records the champion's 0.00 pp response to ±10% crude/FX perturbations. Therefore, Seasonal Naive is a baseline forecaster, not a macro-stress model. Use Ridge/SARIMA only for separately labelled scenario analysis; do not silently substitute a challenger for the champion.

## 3. Intended use and restrictions

**Intended use:** one-quarter-ahead IndiGo EBITDA Margin benchmarking for FP&A budgets, working-capital buffer sizing and treasury fuel/FX scenario discussions.

**Intended users:** CFO/FP&A, Treasury/Fuel Risk teams and academic evaluators.

**Out of scope:** public-equity trading signals, automated ticket pricing, route-level profitability allocation, multi-year strategic valuation and extrapolation to competitor airlines.

## 4. Data, timing and regime controls

- Model card training/validation source: 38 raw quarterly observations, 2017 Q1–2026 Q2, reconciled from Bloomberg Income Statement filings; 34 supervised rows after lag/rolling feature creation.
- Chronological split: 20 training rows (2018 Q1–2022 Q4), 7 validation rows (2023 Q1–2024 Q2), and a locked 7-quarter holdout (2024 Q3–2026 Q1).
- Preserve fiscal-quarter ordering and the champion's t−3 seasonal lookup.
- Enforce finalised quarterly cutoff timestamps before inference. Do not expose a forecast if the required actual quarter has not been published.
- Track the vintage and freshness of USD/INR, Brent crude proxy, CPI and WPI inputs used by scenario challengers.
- Treat Brent as a proxy, not IndiGo's actual ATF landed cost. The model card flags COVID-era structural disruption, including the 2020 Q2 EBITDA Margin outlier, as a regime limitation.

## 5. Deployment workflow

1. Register the D5 champion artefact, model tag and data version.
2. Implement the champion's exact seasonal lookup in the prediction service; validate parity against the D5 notebook and model card.
3. Keep Ridge/SARIMA scenario routes separate from the champion forecast.
4. Validate API request/response schemas, missing values, stale inputs and unsupported forecast dates.
5. Connect the HTML frontend to the API and display model tag, forecast period, input vintage and limitations.
6. Keep credentials and provider keys server-side; document environment configuration.
7. Log prediction timestamp, forecast horizon, input vintage, model/data version and output.
8. Monitor source freshness, missingness, schema changes, provider failures, drift and forecast errors once actual outcomes become available.
9. Run end-to-end tests and capture reproducible demo evidence.

## 6. Risk, governance and user-facing caveats

- A one-percentage-point EBITDA Margin error corresponds to approximately ₹180–200 crore quarterly cash flow under the revenue assumptions in the model card.
- Over-prediction during Q4 margin weakness can understate fuel/FX exposure; under-prediction can encourage excessive hedging or overly cautious decisions.
- Always show the point forecast with the empirical error corridor and explain that the corridor is a historical risk buffer, not a guaranteed range.
- Do not present model output as investment advice or an automated operating decision.
- The model card describes aggregated corporate and macroeconomic data with no personal data; retain source licensing restrictions, including Bloomberg vendor terms.

## 7. Existing implementation and evidence locations

- `backend/` — API implementation.
- `frontend/` — user interface.
- `src/connectors/` — USD/INR, Brent, CPI and WPI connectors.
- `src/market_refresh.py`, `src/market_store.py` — refresh and storage workflow.
- `docs/LIVE_DATA_INTEGRATION.md` — live-data integration notes.

The presence of scaffolding or a model card does not by itself prove a validated, deployable service.

## 8. Planned D6 deliverables

- Model integration and feature-parity evidence.
- API contract and API/UI test results.
- Controlled refresh and storage configuration.
- Monitoring plan, thresholds and alert handling.
- Security/configuration review.
- Deployment runbook and reproducible end-to-end demo.

## 9. Exit gate

D6 can be marked complete only after the D5-approved champion is integrated, forecast parity and data cutoffs are tested, stale/missing inputs are safely handled, secrets remain server-side, API/UI end-to-end tests pass, and monitoring/runbook/demo evidence is recorded.
