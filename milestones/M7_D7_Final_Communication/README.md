# M7 / D7 — Final Communication

**Status: IN PROGRESS — draft report, model card and checkpoint presentation received; final submission package and evidence reconciliation remain open.**

## 1. Purpose
Communicate the IndiGo profitability forecasting project to academic evaluators and finance decision-makers. The final narrative must connect the business question, audited data, exploratory findings, model evaluation, prototype, risks and limitations without overstating model performance or production readiness.

## 2. Current source artefacts reviewed

| Artefact | Current state | Use in D7 |
|---|---|---|
| `Final Decision-Maker Report (Draft).pdf` | Draft v1.0, dated 11-Nov-2026 | Main report structure and executive recommendation |
| `Model Card — IndiGo EBITDA Margin Forecaster.pdf` | Model card, November 2026; model tag `d5-v1`, dataset `data-v1.0` | Model identity, intended use, evaluation, restrictions and risks |
| `IndiGo_Capstone_Checkpoint_Flow (1).pptx` | Checkpoint presentation with speaker notes | Project journey, pipeline, roles and next steps |

These are reviewed source artefacts, not confirmation that final versions have been approved or committed to the repository.

## 3. Project story and decision

The project investigates whether historical quarterly EBITDA Margin and macroeconomic indicators can support a one-quarter-ahead forecast for InterGlobe Aviation Ltd. (IndiGo). The decision-maker report recommends Seasonal Naive (same fiscal quarter one year earlier) as the primary forecasting anchor, with Ridge and SARIMA as separately labelled macro-scenario challengers in the interactive dashboard.

The D5 evaluation covers 38 quarterly observations (2017 Q1–2026 Q2), 34 supervised rows, nine candidate models and a locked seven-quarter holdout (2024 Q3–2026 Q1). Seasonal Naive reports holdout MAE 3.95 percentage points, RMSE 4.71 pp and MASE 0.24. The historical 2026 Q3 point forecast is 26.11%, with an empirical error corridor of 16.87%–35.35%. The corridor is a risk buffer, not a model-native confidence interval.

## 4. Model card summary for final communication

- **Champion:** Seasonal Naive benchmark, artefact name `best_ebitda_model.pkl`.
- **Forecast rule:** Predict quarter t+1 from realised EBITDA Margin at t−3 (same fiscal quarter in the prior year).
- **Secondary challengers:** Standardised L2 Ridge and SARIMA(0,1,1)(1,0,0,4) for macro scenario analysis; do not present them as the D5 champion.
- **Model/data tags:** `d5-v1` / `data-v1.0`.
- **Intended use:** FP&A budget benchmarking, working-capital buffer sizing and treasury fuel/FX scenario discussions.
- **Out of scope:** Equity trading signals, automated ticket pricing, route-level profitability allocation, multi-year valuation and extrapolation to competitor airlines.
- **Important caveats:** Small sample, COVID-era structural break/outlier, Brent is a proxy for actual ATF landed cost, and Seasonal Naive does not respond to crude/FX shocks.

## 5. Presentation and checkpoint narrative

The checkpoint deck describes the work from D1 through D6, the historical-data pipeline, live market telemetry, econometric modelling, a grounded AI analyst and the Streamlit dashboard. It includes speaker notes and team responsibility descriptions. Before final presentation:
- Confirm team role assignments against the actual agreed contribution record.
- Update the checkpoint timeline/status so it reflects final, verified milestone dates and current completion.
- Explain that the live SARIMAX dashboard model is a scenario/application component and is not one of the nine D5 holdout candidates.
- Validate SARIMAX on the same seven-quarter holdout before quoting its separate ₹95.86 crore projection as an evaluated result.

## 6. Critical reconciliation before final sign-off

1. **Target definition:** The checkpoint deck says the original charter specified PAT Margin while modelling/evaluation use EBITDA Margin. State this scope evolution consistently and update any final charter/summary language. Do not describe PAT Margin as the modelled target.
2. **Model comparison:** D5 selects Seasonal Naive. The app's SARIMAX(1,1,1) with exogenous regressors and Ridge scenarios are distinct implementation/challenger components. Do not conflate this with the model-card SARIMA(0,1,1)(1,0,0,4) challenger or the nine D5 candidates.
3. **SARIMAX validation:** The checkpoint deck explicitly flags that the application SARIMAX was not among the nine D5 candidates and needs evaluation on the same holdout before its ₹95.86 crore projection is presented as validated.
4. **Forecast period:** The 26.11% figure is a historical D5 forecast for 2026 Q3, not a current live forecast.
5. **Deployment claims:** Describe the Streamlit dashboard, live yfinance telemetry, offline fallback and Groq-grounded analyst only to the extent supported by a reproducible demo and current code.
6. **Data and licence:** Preserve the model card's Bloomberg vendor restriction and cite public/external sources consistently.

## 7. Required D7 deliverables

- Final decision-maker report (approved PDF and editable source).
- Final model card aligned with the D5 champion and actual application challengers.
- Final presentation with reviewed speaker notes.
- Reproducible demo runbook, environment/setup steps and fallback instructions.
- Evidence pack: final metric tables, dataset/model tags and hashes, application screenshots or demo record, references and team contribution record.
- Final review/sign-off checklist and repository release/tag.

## 8. Suggested final report structure

1. Executive summary and decision.
2. Business context, problem statement, scope and target definition.
3. Data sources, audit, quality and governance.
4. EDA findings and business interpretation.
5. Modelling methodology, feature design and chronological split.
6. D5 model comparison, holdout results, leakage controls and uncertainty.
7. Deployment architecture, dashboard, live data and AI analyst.
8. Business use cases, risk controls and limitations.
9. Conclusion, recommendations and future improvements.
10. References and appendices.

## 9. Exit gate

D7 can be marked complete only after the report, model card, slides and speaker notes are final; the PAT-versus-EBITDA scope history is reconciled; application SARIMAX claims are validated or clearly labelled exploratory; the demo is reproducible; references and contributions are checked; and all final claims trace to versioned repository evidence.
