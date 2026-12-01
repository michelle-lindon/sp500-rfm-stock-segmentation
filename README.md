[README.md](https://github.com/user-attachments/files/35706565/README.md)
# Market Analysis and Stock Segmentation Using RFM

6BUIS017W CRM & CM with Business Intelligence – Individual Coursework (CWK1)

Business intelligence analysis of S&P 500 shares using weekly return, weekly beta and adapted Recency, Frequency and Monetary (RFM) measures of trading activity, clustered with Ward agglomerative clustering and K-means.

## Repository contents

| Path | Contents |
| --- | --- |
| `6BUIS017W_CW1_Michelle_SP500_RFM.ipynb` | Google Colab notebook covering Tasks 1, 2 and 3 |
| `data/raw/` | Raw data snapshots: constituent list (original and cleaned), daily market data, benchmark data |
| `outputs/tables/` | Feature table, validation logs, cluster assignments and all result tables |
| `outputs/figures/` | All figures used in the report |
| `sp500_segmentation_mart.zip` | SQLite data mart (unzip to `outputs/data_mart/sp500_segmentation_mart.db`) |

## Study design

| Item | Value |
| --- | --- |
| Share universe | S&P 500 constituents from Wikipedia, retrieved 1 December 2026 (UTC) |
| Data source | yfinance 0.2.66 (`auto_adjust=False`, `actions=True`) |
| Benchmark | ^GSPC |
| Study period | 1 January 2021 to 1 January 2025 (end date exclusive) |
| Shares retained | 486 of 503 (exclusion log: `outputs/tables/inclusion_exclusion_log.csv`) |
| Weekly returns | Friday-ending weeks, 207 aligned weeks; incomplete final week dropped |
| Observation date | 31 December 2024 |
| RFM window | Latest 60 trading sessions (7 October – 31 December 2024) |
| High-volume rule | Volume > 2 × mean of the preceding 20 sessions (day tested excluded) |
| Clustering | Ward (Euclidean) and K-means (k-means++, n_init = 50, seed = 42), k = 3 for both matrices |

### Exclusions (17)

- No price data downloaded: FDXF, HONA, Q, SNDK, VYLR
- Unequal history (listed after the study start): APP, CEG, COIN, EXE, GEHC, GEV, HOOD, RDDT, SOLV, VLTO
- Negative or zero volume: FERG, SW

Because a current constituent list is applied to historical data, the sample is subject to survivorship bias.

## Software

| Package | Version |
| --- | --- |
| Python | 3.13.18 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| scipy | 1.16.3 |
| scikit-learn | 1.6.1 |
| yfinance | 0.2.66 |

## How to reproduce

1. Open the notebook in Google Colab and run the **Import libraries**, **Settings** and **Folders** cells.
2. To reproduce exactly, use the saved snapshots in `data/raw/` and `outputs/tables/`. Re-running Task 1.1 downloads fresh data, which may differ slightly from these snapshots.
3. Run the notebook from top to bottom. Tasks 2 and 3 read their inputs from `outputs/tables/`, so they can also be run on their own after the three setup cells.

Note: the clusters are descriptive summaries of 2021–2024 behaviour and are not investment recommendations or forecasts.
