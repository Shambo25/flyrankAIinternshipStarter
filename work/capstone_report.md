# Capstone Report — CTR / Engagement Opportunity Scoring

- **Author:** Shambo Saha
- **Lane:** CTR / Engagement Opportunity Scoring
- **Date:** 2026-12-25
- **Dataset Scope:** `fact_content_daily_performance`, `month=2026-03` (200,000-row cap); `month=2026-06` and `_sample` remain sealed.

## Abstract
Among visible Google Search rows in `month=2026-03` (`gsc_avg_position > 0`), we trained a leakage-audited logistic regression pipeline on pre-outcome visibility signals to rank pages for directional CTR / engagement triage. On a client-grouped validation split (`n=14,778`, base rate `0.0857`), the leak-free model achieved PR-AUC `0.4118` and ROC-AUC `0.797`, compared with `0.1775` and `0.503` for the rank-band visibility baseline.

## Problem Framing & Data Safety
- **Decision supported:** Ranks candidates for directional metadata, snippet, or refresh review—never an automated publish trigger or causal ranking claim.
- **Leakage & grouping:** Excluded `client_hash_id`, `content_hash_id`, and `report_date` from `X`; grouped train/validation splits by `client_hash_id`. Caught and removed an initial `1.0000 / 1.000` target-leakage run caused by `has_gsc_clicks` and `ctr_pct_calc`.
- **Public safety:** No client names, domains, URLs, private queries, tokens, or raw data exports.

## Baseline & Model Evaluation
| Model | Val Rows | Base Rate | PR-AUC | ROC-AUC |
| :--- | ---: | ---: | ---: | ---: |
| `rule_baseline_pos4_20_x_log1p_imp` | 14,778 | 0.0857 | 0.1775 | 0.5030 |
| `logreg_pipeline_leak_free` | 14,778 | 0.0857 | 0.4118 | 0.7970 |

## Interpretation, Limitations & Recommendations
- **Interpretation:** Pre-outcome visibility and availability features separate positive-click rows substantially better than the simple `4–20` position-band heuristic on this slice.
- **Limitations:** Observational single-month slice (`month=2026-03`), directional decision-support only, no causal refresh lift or Google algorithm claims.
- **Recommendations:** Exported `work/outputs/capstone_metrics.csv`, `work/outputs/model_vs_baseline.png`, and `work/outputs/top_opportunity_queue.csv` (with a `gsc_impressions >= 100` guardrail) from `work/notebooks/capstone.ipynb`.

## Acknowledgments & Data Credits
Built on the FlyRank ML Internship dataset — [https://flyrank.ai](https://flyrank.ai).
