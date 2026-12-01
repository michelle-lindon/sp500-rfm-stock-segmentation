# Market Analysis and Stock Segmentation Using RFM

**Module:** 6BUIS017W CRM & CM with Business Intelligence – Individual Coursework CWK1 (CRM Case Study)
**Student:** Michelle Lindon |IIT ID: 20231084 | UoW ID: w2052140 

This repository contains the Google Colab notebook, data snapshot and outputs for my CWK1 analysis. It segments 486 S&P 500 shares in two separate ways:

- **Risk and return:** mean weekly return and weekly beta against the S&P 500 (^GSPC).
- **Trading activity:** an adapted RFM model (Recency, Frequency, Monetary) built around unusually high-volume trading days.

Both views are clustered with Ward agglomerative clustering and K-means, compared, stress-tested by removing Monetary, and linked to a proposed BI data mart.

> The clusters describe how shares behaved in 2021–2024. They are not forecasts, trading signals or evidence of diversification.

---

## Repository contents

| File | Description |
| --- | --- |
| `6BUIS017W_CW1_Michelle_SP500_RFM.ipynb` | Complete notebook (Tasks 1–3), saved with all outputs |
| `cwk1_data_and_outputs.zip` | Raw data snapshot plus every output table and figure from the final run; also used by the notebook as its cached fallback |
| `requirements.txt` | Exact package versions used in the final run |
| `README.md` | This file |

## Key outputs (inside `cwk1_data_and_outputs.zip`)

| Requirement | File |
| --- | --- |
| Feature table (one row per included share) | `outputs/tables/feature_table.csv` |
| Cluster assignments for the four baseline solutions | `outputs/tables/cluster_assignments_baseline.csv` |
| Share selection, validation and exclusions | `outputs/tables/inclusion_exclusion_log.csv`, `validation_summary.csv` |
| Worked RFM example (AAPL) | `outputs/tables/worked_example_rfm.csv` |
| Cluster-count evidence (k = 2–8) | `outputs/tables/task2_ward_k_evaluation.csv`, `task2_kmeans_k_evaluation.csv` |
| Cluster profiles (original units) | `outputs/tables/task2_profile_*.csv` |
| RFM correlation table | `outputs/tables/task2_rfm_correlation_pearson.csv` |
| Monetary-removal sensitivity (ARI, traded value) | `outputs/tables/task2_monetary_removal_summary.csv`, `task2_traded_value_profiles.csv` |
| Data mart design (Task 3.1) | `outputs/tables/task3_data_mart_schema.csv` |
| Figures (dendrograms, elbow/silhouette, cluster plots, heatmaps) | `outputs/figures/` (11 PNG files) |
| Run settings, observation date and package versions | `outputs/run_metadata.json` |
| Raw data snapshot | `data/raw/` (constituent list, daily prices, benchmark, `snapshot_metadata.json`) |

---

## Study design

| Item | Setting |
| --- | --- |
| Constituents | Current S&P 500 list from Wikipedia (503 symbols), retrieved 2026-12-01 22:21 UTC |
| Prices and volume | Yahoo Finance via `yfinance` 0.2.66, `auto_adjust=False`, `actions=True` (Adj Close, Close, Volume, dividends, splits) |
| Benchmark | ^GSPC (S&P 500 index) |
| Study period | 2021-01-01 to 2025-01-01 (end date exclusive); 1,005 trading days |
| Shares retained | 486 (17 excluded by the Task 1.2 validation rules; see `inclusion_exclusion_log.csv`) |
| Missing prices filled | None |
| Weekly returns | Friday-ending weeks, Adj Close; 207 aligned weeks per share; incomplete week ending 2025-01-03 dropped |
| Observation date | 2024-12-31 |
| RFM | High-volume day = volume > 2 × mean of the previous 20 sessions (excluding the day itself); R in calendar days; F and M over the last 60 sessions; M = Σ Close × Volume (USD) |
| Clustering | Ward (Euclidean) and K-means (k-means++, `n_init=50`, `random_state=42`) on two separately standardised matrices: risk-return, and R, F, log1p(M). k = 3 selected for all four solutions |

---

## How to run

1. Open `6BUIS017W_CW1_Michelle_SP500_RFM.ipynb` in Google Colab.
2. Select **Runtime → Run all**.
3. The notebook first tries a live download, then prints the data source and retrieval time it used.
4. All tables and figures are written to `outputs/`. The final cell zips `data/` and `outputs/` and downloads them together with `requirements.txt`.

## Cached-data fallback

If the live download from Wikipedia or Yahoo Finance fails or comes back incomplete, the notebook automatically reloads the saved snapshot. It looks for a local `data/raw/` folder first, then for `cwk1_data_and_outputs.zip` in this repository. The snapshot passes exactly the same validation checks as live data, and `snapshot_metadata.json` keeps the original retrieval time and settings, so the run always reports where its data came from.

To test the fallback, set `FORCE_CACHE = True` in the Settings cell, run all, then set it back to `False`.

## Reproducibility

- Settings, seeds, windows, the observation date and package versions are saved in `outputs/run_metadata.json` (calculation version v1.0).
- Yahoo Finance revises adjusted prices and Wikipedia's constituent list changes over time, so a later live run may differ slightly. Use the cached snapshot to reproduce the exact figures in the report.
- Every validation step raises an error rather than silently continuing, so a run that completes has passed all checks.

