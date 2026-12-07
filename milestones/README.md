# Capstone Milestone Archive — IndiGo Profitability Intelligence

**Primary target:** Next-quarter EBITDA Margin (%) = EBITDA / Revenue from Operations × 100.

## Executive milestone overview

| Module | Deliverable | Focus | Status | Workspace |
|---|---|---|---|---|
| M1 | D1 — Project Charter | Business problem, target, scope, stakeholders and delivery plan | **Completed** | [M1](M1_D1_Project_Charter/) |
| M2 | D2 — Data Audit | Source register, definitions, quality, lineage and governance | **Completed** | [M2](M2_D2_Data_Audit/) |
| M3 | D3 — Exploratory Data Analysis | EBITDA-margin EDA, distributions, hypotheses and insights | **Completed** | [M3](M3_D3_Exploratory_Data_Analysis/) |
| M4 | D4 — Model Training | Target/features, baselines, candidate models and training evidence | **Completed — updated 7-Dec-2026** | [M4](M4_D4_Modelling/) |
| M5 | D5 — Model Evaluation & Validation | Holdout evaluation, leakage audit, error costs, robustness and uncertainty | **Completed** | [M5](M5_D5_Model_Evaluation/) |
| M6 | D6 — Deployment & Monitoring | Approved model integration, API/UI, refresh, testing and monitoring | **In Progress** | [M6](M6_D6_Deployment_Monitoring/) |
| M7 | D7 — Final Communication | Final report, model card, presentation and reproducible demo | **Todo** | [M7](M7_D7_Final_Communication/) |

## Delivery sequence

`M1/D1 → M2/D2 → M3/D3 → M4/D4 → M5/D5 → M6/D6 → M7/D7`

D1–D5 are recorded as completed. M6 / D6 is the active development milestone; M7 / D7 remains Todo.

## Latest D4 evidence — updated 7-Dec-2026

The latest five-page expanded report is `ANCP_T##_D4_Expanded_Model_Training_Report(3).pdf`; the matching updated notebook is `ML_Model_Training(8).ipynb`. The assignment uses 38 raw quarterly observations (2017 Q1–2026 Q2), 34 usable supervised rows, ten features and a chronological 20/7/7 train-validation-test split. Nine candidate approaches are compared. Seasonal Naive is selected using validation MAE 7.470; saved test MAE/RMSE/MASE are 3.948/4.714/0.237. The notebook records a next-quarter point forecast of 29.93 EBITDA Margin units, conditional on input availability at the forecast cutoff. The report explicitly cautions that this is not a guaranteed result and that the small sample limits generalisation.

The exact source workbook hash/version and clean-run environment are not pinned in the supplied report. The oil benchmark is a proxy, not a confirmed measure of IndiGo's actual ATF purchase cost. These reproducibility and feature-timing controls remain visible for the deployment handoff. Keep the D4 recorded forecast distinct from the separate D5 corrected forecast; do not silently overwrite historical D4 evidence.

## Latest D5 evidence

The four-page executive decision memorandum `ANCP_T___D5_v1.pdf` documents a seven-quarter holdout (2024 Q3–2026 Q1), leakage checks, candidate comparisons, forecast-error costs and limitations. D5 is recorded as completed, with small-sample and rolling-origin limitations preserved. This does not mean deployment is complete.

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
