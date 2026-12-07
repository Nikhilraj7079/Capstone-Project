# M7 / D7 — Final Communication: Milestone Control

**Status: IN PROGRESS — draft report, model card and checkpoint deck reviewed; final acceptance is pending.**

## 1. Purpose
Prepare a consistent, decision-focused final submission for the IndiGo next-quarter EBITDA Margin forecasting capstone. Every material claim must trace to a reviewed milestone artefact, code output or reproducible application demonstration.

## 2. Inputs received and reviewed
- `Final Decision-Maker Report (Draft).pdf` — draft v1.0, 11-Nov-2026.
- `Model Card — IndiGo EBITDA Margin Forecaster.pdf` — November 2026, `d5-v1` / `data-v1.0`.
- `IndiGo_Capstone_Checkpoint_Flow (1).pptx` — checkpoint deck and speaker notes.
- D1–D6 milestone records, with D5 holdout results and D6 deployment contract.

## 3. Locked facts for D7 narrative
- Forecast target: one-quarter-ahead EBITDA Margin (%), not PAT Margin.
- D5 champion: Seasonal Naive, same fiscal quarter one year prior.
- D5 holdout: seven quarters, 2024 Q3–2026 Q1.
- D5 champion metrics: MAE 3.95 pp, RMSE 4.71 pp, MASE 0.24; validation MAE 7.47 pp.
- Historical D5 2026 Q3 forecast: 26.11%; empirical corridor 16.87%–35.35%, explicitly not a model-native confidence interval.
- Ridge and SARIMA are macro-scenario challengers in the model card; the app's SARIMAX(1,1,1) implementation is a separate component and must not be conflated with the D5 champion or model-card SARIMA specification.

## 4. Mandatory reconciliation checks
| Check | Required action |
|---|---|
| Charter target versus modelling target | Explain original PAT Margin framing and subsequent EBITDA Margin scope; final target must consistently be EBITDA Margin |
| D5 champion versus app model | Present Seasonal Naive as D5 champion; label Ridge/SARIMA/SARIMAX outputs as challengers or application scenarios |
| SARIMAX ₹95.86 Cr projection | Validate app SARIMAX on the identical D5 seven-quarter holdout or label the projection exploratory/unvalidated |
| Forecast date | Identify 26.11% as a historical 2026 Q3 forecast, not a live current-period prediction |
| Live-data and AI claims | Verify yfinance feeds, offline fallback, Groq grounding and dashboard through a reproducible demo |
| Team contributions | Confirm names, roles and checkpoint leads against the team's agreed record |
| Data provenance | Cite sources and retain Bloomberg vendor-use restrictions |

## 5. D7 acceptance checklist
- [ ] Final report approved and versioned.
- [ ] Model card aligned to the D5 champion and application challengers.
- [ ] Final slides and speaker notes checked for metric/model consistency.
- [ ] PAT-versus-EBITDA target evolution explained consistently.
- [ ] SARIMAX app projection validated on D5 holdout or explicitly labelled exploratory.
- [ ] Dashboard demo reproduced from documented environment and setup.
- [ ] Offline fallback and API/data-feed failure behaviour demonstrated.
- [ ] References, data lineage, dataset/model tags and hashes checked.
- [ ] Team contribution record confirmed.
- [ ] Final artefacts committed and release/tag created.

## 6. Deliverable paths
Planned final artefacts:
- `03_DELIVERABLES/Final_Capstone_Report.pdf`
- `03_DELIVERABLES/Model_Card.md`
- `03_DELIVERABLES/Final_Presentation.pptx`
- `03_DELIVERABLES/Speaker_Notes.md`
- `03_DELIVERABLES/Demo_Runbook.md`
- `04_EVIDENCE/` — reproducibility, screenshots, review and sign-off.

## 7. Exit gate
D7 remains open until all required deliverables are final, all critical reconciliation items are resolved, the demo is reproducible, and final claims have traceable evidence. Receipt of drafts is not equivalent to final approval.
