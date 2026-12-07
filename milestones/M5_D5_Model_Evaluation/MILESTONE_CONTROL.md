# M5 / D5 — Model Evaluation: Milestone Control

**Status: COMPLETED WITH DOCUMENTED LIMITATIONS**  
**Evidence:** `ANCP_Team-K_D5_v1.pdf` (15-Nov-2026; four-page Executive Decision Memorandum).

## Purpose
Evaluate next-quarter EBITDA Margin forecasts out of sample, audit leakage, compare the selected model against alternatives, and translate forecast errors into business risk.

## Frozen evaluation design
- 38 quarterly observations (2017 Q1–2026 Q2); 34 usable supervised rows.
- Chronological, unshuffled split: 20 training / 7 validation / 7 test.
- Locked test block: 2024 Q3–2026 Q1 (7 quarters).
- Nine candidate models evaluated.
- Validation MAE used for model selection; test set evaluated after selection.

## Model decision
Seasonal Naive (same quarter one year earlier; shift(3) for a one-quarter-ahead forecast) is selected as the primary benchmark. ETS and Gradient Boosting are secondary cross-checks.

| Metric | Result |
|---|---:|
| Validation MAE | 7.47 pp |
| Test MAE | 3.95 pp |
| Test RMSE | 4.71 pp |
| Test MASE | 0.24 |
| 2026 Q3 point forecast | 26.11% |
| 95% empirical band | 16.9%–35.4% (±9.24 pp) |

The D5 memorandum identifies the earlier 29.93% draft as a seasonal alignment error. Do not use 29.93% as the D5 forecast.

## Leakage and control checks
Chronological split, causal feature/target alignment, training-only scaling, training-only MASE denominator and validation-only model selection are all marked PASS. Foundation-model memorisation is N/A. Forecast-origin publication cutoff is PASS only if current-quarter EBITDA and macro means are final by the forecast date; otherwise use t-1 inputs.

## Business and robustness findings
- Approximate quarterly revenue: ₹18,000–20,000 crore; one margin pp ≈ ₹180–200 crore.
- Test MAE of 3.95 pp implies an estimated ₹710–790 crore average quarterly cash-flow variance.
- Over-prediction may cause delayed hedging, capacity over-commitment and liquidity/covenant stress; the memo rates its example critical.
- Under-prediction may cause over-hedging, idle cash and premature discounting; the memo rates its example moderate.
- Seasonal Naive is weaker around Q4 inflections and is insensitive to crude/FX shocks.
- Global crude is only a proxy for actual ATF landed cost; seven test quarters make rankings provisional.

## Outstanding controls before production
1. Pin the exact `EDA ANALYSIS.xlsx` source version and SHA-256.
2. Demonstrate a clean notebook/script run in a documented environment.
3. Enforce forecast-origin data publication cut-offs.
4. Validate the feature schema, especially daily versus monthly oil input.
5. Extend evaluation with rolling-origin backtesting and refresh monitoring.
6. Treat the empirical band as a risk buffer, not a model-native confidence interval.

## Exit gate
D5 is closed as a submitted evaluation and validation deliverable. Production readiness is not implied; the controls above remain downstream deployment requirements.
