# D3 EDA Handoff — M4 Input Record

**Received:** 7 December 2026  
**Purpose:** Record the refreshed D3 dataset and executed EDA notebook supplied for use as M4 modelling input evidence.

## Files supplied
- `EDA ANALYSIS(8).xlsx` — worksheet `Sheet1`.
- `ANCP_T##_D3_EDA_New_Dataset_EXECUTED_UPDATED.ipynb` — refreshed D3 EDA notebook; its workbook reference was changed from `EDA ANALYSIS(5).xlsx` to `EDA ANALYSIS(8).xlsx`, then successfully executed with zero cell errors. The refreshed notebook is attached to this conversation as a downloadable file; it is not a binary GitHub commit.

## Verified workbook profile
- 38 rows × 9 columns.
- Calendar-quarter coverage: 2017 Q1–2026 Q2.
- Fields: Year, Quarter (Calendar), PAT Margin, EBITDA Margin, USD INR (Quarterly Mean), CPI inflation (Quarterly Mean), WPI inflation (Quarterly Mean), Oil benchmark(DAILY) (Quarterly Mean), Oil benchmark(MONTHLY) (Quarterly Mean).
- Missing cells: 0.
- Exact duplicate rows: 0.
- Duplicate Year + Quarter keys: 0.

## EDA panel
The notebook deliberately selects 8 columns for EBITDA-focused analysis: Year, quarter, EBITDA Margin, USD/INR, CPI, WPI, daily oil proxy and monthly oil proxy. PAT Margin remains in the source workbook but is excluded from the EDA outcome panel.

## Data quality summary
- EBITDA Margin count: 38.
- Mean: 12.306%.
- Median: 15.000%.
- Standard deviation: 14.255 percentage points.
- Minimum: −36.667%.
- Maximum: 29.933%.

## Integrity fingerprints
- Workbook SHA-256: `0c2a79065faaee48cec6393f79ff330a98a9eb20c1add3e87e8a45dd7e1c0f46`.
- Refreshed executed notebook SHA-256: `2ef3fdd55450f9c9bdb6aef2727a7e6facd2a782662790c7542706e6b5dc157f`.

## Modelling handoff cautions
1. The workbook does not specify the exact oil benchmark identity or units; treat both oil series as supplied proxies, not confirmed IndiGo ATF purchase costs.
2. The D3 EDA tests exploratory associations and does not establish causation.
3. D4's model-ready feature matrix is governed by the D4 training notebook. Do not automatically treat all EDA columns as model features.
4. Preserve chronological ordering, avoid random shuffling, and ensure each feature was available at the forecast origin.
5. D4's existing 38 raw observations / 34 supervised rows / 20-7-7 chronological split and submitted model results remain the D4 training record unless the D4 model notebook is separately rerun on a changed modelling input.

**Storage note:** This handoff record and dataset profile are committed in M4 documentation. The uploaded XLSX and refreshed executed IPYNB remain conversation files; they are not binary GitHub repository uploads.
