# Capstone Milestone Archive — IndiGo Profitability Intelligence

**Primary target:** Next-quarter EBITDA Margin (%) = EBITDA / Revenue from Operations × 100.

## Executive milestone overview

| Module | Deliverable | Focus | Status | Workspace |
|---|---|---|---|---|
| M1 | D1 — Project Charter | Business problem, target, scope, stakeholders and delivery plan | **Completed** | [M1](M1_D1_Project_Charter/) |
| M2 | D2 — Data Audit | Source register, definitions, quality, lineage and governance | **Completed** | [M2](M2_D2_Data_Audit/) |
| M3 | D3 — Exploratory Data Analysis | EBITDA-margin EDA, distributions, hypotheses and insights | **Completed** | [M3](M3_D3_Exploratory_Data_Analysis/) |
| M4 | D4 — Model Training | Target/features, baselines, candidate models and training evidence | **Completed — updated 7-Dec-2026** | [M4](M4_D4_Modelling/) |
| M5 | D5 — Model Evaluation & Validation | Holdout evaluation, leakage audit, error costs, robustness and uncertainty | **Completed — updated from D5 memorandum** | [M5](M5_D5_Model_Evaluation/) |
| M6 | D6 — Deployment & Monitoring | Approved model integration, API/UI, refresh, testing and monitoring | **In Progress** | [M6](M6_D6_Deployment_Monitoring/) |
| M7 | D7 — Final Communication | Final report, model card, presentation and reproducible demo | **Todo** | [M7](M7_D7_Final_Communication/) |

## Delivery sequence

`M1/D1 → M2/D2 → M3/D3 → M4/D4 → M5/D5 → M6/D6 → M7/D7`

D1–D5 are recorded as completed. M6 / D6 is the active development milestone; M7 / D7 remains Todo.

## M4 / D4 evidence — updated 7-Dec-2026

The latest five-page expanded report and matching updated notebook use 38 raw quarterly observations (2017 Q1–2026 Q2), 34 usable supervised rows, ten features and a chronological 20/7/7 train-validation-test split. Nine candidate approaches are compared. Seasonal Naive is selected using validation MAE 7.470; saved test MAE/RMSE/MASE are 3.948/4.714/0.237. The notebook's 29.93 point forecast is retained as the D4 submission output and distinguished from D5's corrected seasonal-alignment forecast.

## M5 / D5 evidence — updated from the submitted memorandum

The four-page `ANCP_Team-K_D5_v1.pdf` (15-Nov-2026) selects Seasonal Naive as the primary next-quarter EBITDA-margin benchmark. It evaluates nine candidates on a chronological 20/7/7 split and a seven-quarter locked holdout (2024 Q3–2026 Q1). Seasonal Naive records validation MAE 7.47 pp, test MAE 3.95 pp, test RMSE 4.71 pp and MASE 0.24. The memorandum's 2026 Q3 forecast is 26.11%, with a 95% empirical band of 16.9%–35.4% (±9.24 pp). It documents leakage checks, asymmetric forecast-error costs, Q4 inflection weakness, macro-shock sensitivity limitations and source-data/reproducibility caveats. The memo explicitly corrects the earlier 29.93% draft as a seasonal-alignment error. Seven test quarters make rankings provisional; the empirical band is a risk buffer, not a model-native interval.

## Standard artifact rule

A README or folder is not proof that a binary deliverable is in GitHub. File manifests must distinguish received files from committed files. Do not claim a PDF or notebook has been uploaded until its exact repository path is verified.

## Data ownership

| Module | Data responsibility |
|---|---|
| M1 | Define target and required data; no analytical data ownership |
| M2 | Own source provenance, definitions, audit and quality controls |
| M3 | Own exact EDA panel and exploratory outputs |
| M4 | Own versioned modelling dataset, feature engineering, splits and experiments |
| M5 | Freeze/evaluate M4 model and data vintage; own holdout predictions and error evidence |
| M6 | Consume D5-approved model and feature contract; own runtime/monitoring data |
| M7 | Reference approved versions for final communication |

## Governance links

- [Milestone Register](MILESTONE_REGISTER.csv)
- [Project Status and Work Log](../docs/PROJECT_STATUS_AND_WORKLOG.md)
- [Project Data Hub](../data/README.md)
- [Workflow and Data Governance](../docs/WORKFLOW_AND_DATA_GOVERNANCE.md)
