# Dubai Metro Station Profiling

Clusters Dubai Metro stations by how passengers use them, and tracks how each station's type changes over time. The proposed method is **ST-GRSC** (spatio-temporal graph-regularised spectral clustering), compared against K-means, Ward, DBSCAN and plain spectral clustering.

BITS Pilani Dubai, CS F415 Data Mining, Semester I 2026-27. Team: Chaitanya Narkedamilly, Syed Ashfaque Hussain, Pokala Aryan Chandra.

## Status

| Stage | State |
|---|---|
| Dataset analysis | Done: `notebooks/01_dataset_profile.ipynb`, `notebooks/02_ten_parts_profile.ipynb` |
| Raw data, 10 parts (10.5 million rows) | Done: local `data/raw/` and S3 |
| AWS pipeline (S3, Glue, Athena) | Done, including the feature table; matches the local build exactly |
| Feature table (244 rows x 17 features) | Done: built in Athena, exported to `results/features/features.parquet` |
| Station graph (`edges.csv`) | Done: `reference/` holds `stations.csv`, `line_order.csv` and `edges.csv` (244 spatial + 191 temporal links), built by `scripts/build_stations.py` and `scripts/build_edges.py` |
| Validation labels | Done: 12 web-sourced labels in `results/hand_labels.csv` |
| Clustering methods | Done: K-means `03`, Ward `04`, DBSCAN `05`, spectral and ST-GRSC `06`, Leiden + mix `08` (notebooks/) |
| Comparison of all methods | Done: `notebooks/08_leiden_profiling.ipynb`, tables under [Results](#results) |

## Repository layout

```
.
├── README.md
├── requirements.txt            Python packages for the notebooks and scripts
├── .gitignore                  keeps data/ and infra/config.local.sh out of git
├── data/                       NOT in git
│   └── raw/                    raw CSVs (ridership parts, stations, lines, official summary)
├── notebooks/
│   ├── 01_dataset_profile.ipynb    analysis of the first part only (1.05M rows)
│   └── 02_ten_parts_profile.ipynb  the same analysis on all 10 parts
├── src/
│   ├── build_features.py       local cross-check: builds the same feature table from data/raw/
│   └── landuse_labels.py       OpenStreetMap counts around each station (context only)
├── scripts/
│   └── download_parts.py       downloads chosen parts from data.dubai into data/raw/
├── sql/                        Athena SQL, run in order by pipeline/run_all.sh
│   ├── 01_external_tables.sql
│   ├── 02_curated_ridership.sql
│   ├── 03_band_counts.sql
│   ├── 04_station_window_totals.sql
│   ├── 05_row_audit.sql
│   └── 06_features.sql        the 17 features and their z-scores
├── pipeline/
│   ├── upload_raw.sh           copies data/raw/ to S3 (project owner only)
│   ├── run_all.sh              rebuilds every curated table, then runs verify.sh
│   ├── verify.sh               10 checks against the notebook numbers
│   ├── export_features.*       downloads Athena's feature tables into results/features/
│   ├── athena.sh               helper: run a query, wait, fail on error
│   └── compare_with_local.*    checks Athena's counts against the local feature build
├── infra/                      AWS setup (project owner only)
│   ├── config.sh               shared names: bucket, region, workgroup, role
│   ├── config.local.example.sh template for config.local.sh (git-ignored)
│   ├── 01_create_resources.sh  bucket, Glue database, Athena workgroup, budget
│   ├── 02_team_access.sh       team role and IAM users
│   ├── 99_teardown.sh          deletes the AWS resources
│   ├── team_policy.json        what the team role may do
│   └── user_self_service_policy.json
├── results/
│   ├── profile/                tables from notebook 01, plus the draft station map
│   ├── profile_10parts/        tables from notebook 02
│   ├── features/               the feature table handed to the models (exported from Athena)
│   ├── hand_labels.csv         12 stations with an expected type from public sources
│   └── landuse/                OpenStreetMap counts and map-based labels (context only)
├── figures/                    charts from the notebooks
└── docs/
    └── TEAM_SETUP.md           AWS sign-in and pipeline steps for teammates
```

## Data

**Source:** [Dubai Metro Ridership](https://data.dubai/en/l/466403), Roads and Transport Authority, published on Data Dubai under the Dubai Open Data Licence (attribution required, no resale).

The full export is 3,134 parts of about 147 MB each (about 484 GB, about 3.3 billion rows), named `metro_ridership_2026-07-21_18-21-58_NNNN.csv`. We use **10 parts spread across the list**, because neighbouring parts share many identical rows while distant parts share almost none:

`0001, 0002, 0300, 0586, 0900, 1186, 1500, 1786, 2100, 2386`

Other files in `data/raw/`:

| File | Rows | Use |
|---|---|---|
| `metro_stations_*.csv` | 55 | station IDs, lines, coordinates, opening dates |
| `metro_lines_*.csv` | 2 | Red and Green line names |
| `Number_of_Metro_Ridership_by_Lines_2026-11-05.csv` | 3,518 unique | official monthly riders per station, 2021 to 2026, used only to validate the sample |

### What one ridership row is

One card tap at one station gate. It is a sample, not every rider, and it is not a trip: start and end station are almost always the same, so there is no origin-destination information.

| Column | Example | Meaning |
|---|---|---|
| `end_location` | Business Bay Metro Station | station where the tap happened (the column we use) |
| `start_location` | Business Bay Metro Station | usually the same station, or empty |
| `end_zone`, `start_zone` | Zone 6 | fare zone |
| `line_name` | Red Metro Line | metro line |
| `txn_date` | 2024-10-21 | date of the tap |
| `txn_time` | 17:13:00.000 | time of the tap, or `00:00:00` when the time is missing |
| `txn_type` | Check in | Check in or Check out |
| `load_timestamp` | 2024-11-05T19:09:51Z | when the portal loaded the row (about 14 days after the tap) |

## Data pipeline

Athena builds everything up to and including the feature table. The models then run locally on that one small table.

- **AWS** (the source of record): S3 + Glue Data Catalog + Athena, in `ap-south-1`. `pipeline/run_all.sh` rebuilds every table; `pipeline/export_features.sh` downloads the features into `results/features/`.
- **Local** (cross-check): DuckDB in the notebooks and `src/build_features.py` compute the same feature table from `data/raw/`. It matches Athena's to within 4e-15.

```
data.dubai parts ─download_parts.py─> data/raw/ ─upload_raw.sh─> S3 raw/ (plain CSV)
                                                                   │  Athena external tables
                                                                   ▼
                                               curated_ridership (Parquet, by year/month)
                                                                   │
                                          band_counts, station_window_totals, row_audit
                                                                   │  06_features.sql
                                                                   ▼
                                               features_unscaled, features  (244 rows)
                                                                   │  export_features.sh
                                                                   ▼
                                       s3://<bucket>/curated/features/  (Parquet)
                                                                   │  models read it with awswrangler;
                                                                   │  clustering runs locally
                                                                   ▼
                                   K-means, Ward, DBSCAN, Spectral, ST-GRSC (+ edges.csv)
```

### Cleaning rules, in order

| Step | Rule | Rows left |
|---|---|---|
| Raw rows, 10 parts | | 10,484,655 |
| 1 | Drop rows with no station (`end_location` empty) | 10,475,284 |
| 2 | Drop date-only rows (`txn_time` is `00:00:00`); time-of-day features need a real time | 4,630,593 |
| 3 | Keep rows inside the five study windows | 3,340,959 |
| 4 | Group into station-windows | 245 |
| 5 | Keep station-windows with at least 300 timed taps | **244** |

Decisions behind these rules:

- **Tap station:** `end_location` for every row. It is filled on all but 942 rows of the first part; `start_location` is missing on about 10% of check-ins.
- **Station names:** 69 raw names map to 53 physical stations through `results/profile/station_map_draft.csv`, keyed on (raw name, line) to the stations file `location_id`. `Sharaf DG` is two stations: Red line is today's Mashreq, Green line is the former Al Fahidi. The renames are inferred from the dates each name appears and still need checking against RTA. BurJuman and Union are recorded only under the Red line, so each is one station.
- **Study windows:** tap times exist only in blocks of months (2023 has none), so calendar years would compare different seasons. We use five September-to-February windows: W17/18 (Nov-Feb), W18/19, W19/20, W21/22, W24/25. These also avoid a data format change in June 2025.
- **No de-duplication:** identical timed rows look like different passengers tapping in the same second (twice as common on check-outs, peaking at rush hour), so all rows are kept.
- **Weekend rule:** Friday and Saturday up to 31 Dec 2021, Saturday and Sunday from 1 Jan 2022.

### S3 layout

```
s3://dubai-metro-profiling-<account-id>/
├── raw/ridership/          10 ridership CSVs (never changed)
├── raw/stations/           stations CSV
├── raw/lines/              lines CSV
├── reference/station_map/  draft station map
├── curated/ridership/      year=YYYY/month=MM/ Parquet
├── curated/band_counts/
├── curated/station_window_totals/
├── curated/row_audit/
├── curated/features_unscaled/
├── curated/features/
└── athena-results/         query results
```

### Athena tables (Glue database `dubai_metro`)

| Table | Made by | One row is | Main columns |
|---|---|---|---|
| `raw_ridership`, `raw_stations`, `raw_lines` | `01_external_tables.sql` | a CSV row, all text | the CSV columns |
| `ref_station_map` | `01_external_tables.sql` | a (raw name, line) pair | `raw_name`, `line_name`, `location_id`, `station` |
| `curated_ridership` | `02_curated_ridership.sql` | one tap with a station, including date-only taps | `source_file`, `txn_date`, `txn_type`, `is_check_in`, `location_id`, `station`, `date_only`, `hour_of_day`, `band`, `win`, `is_weekend`, partitions `year`, `month` |
| `band_counts` | `03_band_counts.sql` | station-window-band | `win`, `location_id`, `station`, `band`, `check_ins`, `check_outs` |
| `station_window_totals` | `04_station_window_totals.sql` | station-window | `timed_taps`, `check_ins`, `check_outs`, `weekend_taps`, `passes_minimum` |
| `row_audit` | `05_row_audit.sql` | source file | `raw_rows`, `no_station`, `date_only`, `timed_outside_windows`, `timed_in_windows`, `unmapped_station` |
| `features_unscaled` | `06_features.sql` | station-window passing the 300-tap minimum (244) | keys plus the 17 features |
| `features` | `06_features.sql` | the same 244 rows | keys plus the 17 features, z-scored: the model input |

Parquet cuts the data scanned per query: a three-month query reads 0.1 MB instead of 1,545 MB of CSV, and a two-column query over everything reads 8.1 MB. Curated data is 80 MB against 1,545 MB of raw CSV.

## Feature table

**One row = one station in one window.** Each row summarises every timed tap at that station in that window (median about 11,000 taps).

| Window | Rows | Timed taps |
|---|---|---|
| W17/18 | 47 | 425,595 |
| W18/19 | 45 | 641,446 |
| W19/20 | 46 | 630,175 |
| W21/22 | 53 | 843,378 |
| W24/25 | 53 | 800,365 |
| **Total** | **244** | 3,340,959 |

The one removed row (Energy in W18/19, 254 taps) is listed in `results/features/removed.csv`.

### Time bands

The day is split into five bands. The night (00-05) and early (05-07) bands are merged because night alone had too few taps.

| Band | Hours |
|---|---|
| `00_07` | 00:00 to 06:59 |
| `07_10` | morning peak |
| `10_16` | midday |
| `16_20` | evening peak |
| `20_24` | late evening |

### The 17 features

With `CI_b` and `CO_b` the check-ins and check-outs in band `b` for that station-window:

| Features | Count | Formula | Meaning |
|---|---|---|---|
| `check_in_share_<band>` | 5 | `CI_b / sum(CI)` | when people enter this station (the five add up to 1) |
| `check_out_share_<band>` | 5 | `CO_b / sum(CO)` | when people leave this station (the five add up to 1) |
| `net_flow_<band>` | 5 | `(CI_b - CO_b) / (CI_b + CO_b)`, from -1 to +1 | positive: more people leave from here; negative: more arrive |
| `weekend_share` | 1 | weekend taps / all taps | leisure and shopping signal |
| `volume_share` | 1 | station's taps / all taps in that window | how busy the station is |

Shares are used instead of raw counts because the data is a sample. Example, Business Bay in W24/25: morning net flow -0.58 (people arrive for work) and evening +0.50 (they leave).

### Scaling

Every feature is standardised across the 244 rows: `z = (x - mean) / std`, using the population standard deviation. The means and standard deviations are in `results/features/feature_summary.csv`.

### Files

| File | Contents |
|---|---|
| `features.parquet` | **model input**: keys plus 17 z-scored features, exported from Athena's `features` table |
| `features_unscaled.parquet` | the same rows before scaling, for reading and plotting |
| `removed.csv` | station-windows below 300 timed taps |
| `feature_summary.csv` | mean and standard deviation used for scaling |

Key columns in both Parquet files: `win`, `location_id`, `station`, `timed_taps`, `check_ins`, `check_outs`.

## Validation labels

Clustering has no answer key, so 12 well-known stations were given an expected type **before any clusters existed**, each from a public source (mostly Wikipedia) and recorded with its link in `results/hand_labels.csv`.

| Types used | Business, Residential, Shopping and leisure, Education, Airport, Transfer and hub, Mixed |
|---|---|

- 8 of the 12 stations had never appeared in our charts; the other 4 (BurJuman, Mall of the Emirates, Airport Terminal 3, Financial Centre) had, which the `seen_in_charts` column records.
- Oud Metha and BurJuman also draw on a team member's own experience, marked in `source_kind`.
- These labels are only used to check the clusters, never as model input.

**Map-based labels were tried and not used for validation.** `src/landuse_labels.py` counts OpenStreetMap features within 1 km of every station and assigns a type by rule. It agreed with the web labels for 5 of 12 stations as first designed, and 6 of 12 after fixing two rule flaws (bus stops at metro stations made 13 stations "hubs"; one or two schools made a station "Education"). The remaining gaps come from the map data itself: a mall counts as one feature while a residential area counts as hundreds, and some areas are barely mapped. Both runs are kept in `results/landuse/` (`*_v1_original.csv` is the first). The counts remain useful as background on what surrounds each station.

## Model input and output

**Input, all five methods:** Athena's `features` table, read from `s3://<bucket>/curated/features/`, a 244 x 17 matrix of z-scored features. Every method uses the same matrix so results compare directly. The key columns identify rows and are not used for clustering.

**Extra input, ST-GRSC only:** a station-window graph, planned as `edges.csv`:

- spatial links between neighbouring stations on the same line, within a window;
- temporal links between the same station in consecutive windows (the weighting across the 2- and 3-year gaps is still to be decided).

| Method | Uses the graph |
|---|---|
| K-means | no |
| Hierarchical (Ward) | no |
| DBSCAN | no |
| Spectral clustering (graph weight off) | no |
| ST-GRSC (proposed) | yes |

**Output, planned format, same for every method:** one row per station-window with `win`, `location_id`, `station`, `method`, the settings used (for example `k`, `alpha`) and the assigned `cluster`. DBSCAN marks outliers as noise. From these labels:

- five metrics: silhouette, Davies-Bouldin, Calinski-Harabasz, SSE, and ARI stability over 100 resamples of 80% of rows;
- the ablation: no graph, spatial links only, temporal links only, both;
- cluster profiles, a station-by-window type table, and the list of stations that changed type;
- a check against the 12 validation labels in `results/hand_labels.csv`.

## Results

### Comparison of all methods

From `notebooks/08_leiden_profiling.ipynb`. Every method is refitted on the same 244 x 17 matrix read from S3, and scored the same way. Stability is the mean adjusted Rand index (ARI) over 20 resamples, each keeping 80% of the physical stations, with the standard deviation shown after ±. "Stations changing" counts stations that move to a different group between consecutive windows. BPGC and Adaptive BPGC are experiments, refitted from their branch notebooks (`feature/bpgc-clustering`, `feature/adaptive-bpgc`). The table to use in the report is not decided yet.

**Table 1. Main comparison**

| Method | Groups | Silhouette ↑ | Davies–Bouldin ↓ | Calinski–Harabasz ↑ | SSE ↓ | Stability ARI ↑ | Stations changing ↓ |
|---|---|---|---|---|---|---|---|
| K-means | 6 | 0.270 | 1.313 | 90.9 | 1426 | 0.93 ± 0.04 | 16 |
| Ward | 6 | 0.278 | 1.315 | 81.8 | 1526 | 0.75 ± 0.12 | 8 |
| Spectral | 6 | 0.252 | 1.479 | 77.6 | 1577 | 0.72 ± 0.14 | 25 |
| ST-GRSC (Report 1 proposal) | 6 | 0.230 | 1.511 | 72.6 | 1643 | 0.70 ± 0.15 | 26 |
| GMM (diagonal) | 6 | 0.196 | 1.522 | 85.4 | 1485 | 0.75 ± 0.09 | 10 |
| BPGC (experiment) | 6 | 0.242 | 1.332 | 82.0 | 1523 | 0.82 ± 0.10 | 20 |
| Adaptive BPGC (experiment) | 6 | 0.232 | 1.404 | 78.7 | 1564 | 0.76 ± 0.09 | 23 |
| Leiden + mix | 8 | 0.218 | 1.345 | 72.2 | 1320 | 0.82 ± 0.10 | 12 |
| DBSCAN | 2 + 33 noise | 0.281 | 0.867 | 19.3 | 2896 | not refitted | 11 |

Leiden has 8 communities and the others 6, so its SSE and Calinski–Harabasz are not directly comparable. DBSCAN's silhouette and Davies–Bouldin leave out its 33 noise rows; its own stability is in `05_dbscan.ipynb`.

**Table 2. ST-GRSC ablation** (α = 0.98, k = 6, same stability protocol)

| Variant | Silhouette | Davies–Bouldin | Stability ARI | Stations changing | ARI vs plain spectral |
|---|---|---|---|---|---|
| No graph (plain spectral) | 0.252 | 1.479 | 0.72 | 25 | 1.00 |
| Spatial links only | 0.192 | 1.551 | 0.71 | 24 | 0.54 |
| Temporal links only | 0.252 | 1.422 | 0.76 | 21 | 0.87 |
| Spatial + temporal (ST-GRSC) | 0.230 | 1.511 | 0.70 | 26 | 0.82 |

**Table 3. Normalised cut and agreement on the metro graph**

Normalised cut is measured on one common graph: the dense behavioural similarity used by plain spectral clustering (RBF kernel, σ = median pairwise distance, no map links). The ratio divides by (groups − 1), so about 1 means no structure and lower is better. Agreement is the share of `reference/edges.csv` links whose two ends share a group, adjusted for group sizes. It is circular for methods that use those links (ST-GRSC: both kinds; BPGC and Adaptive BPGC: spatial).

| Method | Groups | NCut ratio ↓ | Spatial agreement (adjusted) | Temporal agreement (adjusted) |
|---|---|---|---|---|
| K-means | 6 | 0.925 | 0.22 | 0.86 |
| Ward | 6 | 0.929 | 0.32 | 0.95 |
| GMM | 6 | 0.927 | 0.18 | 0.91 |
| Spectral | 6 | 0.932 | 0.19 | 0.75 |
| ST-GRSC | 6 | 0.934 | 0.27 | 0.75 |
| BPGC (experiment) | 6 | 0.929 | 0.40 | 0.84 |
| Adaptive BPGC (experiment) | 6 | 0.931 | 0.40 | 0.79 |
| Leiden + mix | 8 | 0.945 | 0.21 | 0.93 |
| DBSCAN (noise as one group) | 3 | 0.972 | 0.07 | 0.71 |

**Reconciliation with the original notebooks.**
- **K-means, Ward and Leiden:** the refits match the saved label files exactly (ARI 1.00).
- **Spectral and ST-GRSC:** the refits are 96–97% the same as the files saved by `06_spectral_stgrsc.ipynb`. The silhouettes there are 0.247 and 0.234, against 0.252 and 0.230 here. The row order differs between the two notebooks.
- **BPGC and Adaptive BPGC:** their branch notebooks reported silhouette 0.243 and 0.264, and stability 0.84 and 0.67. Adaptive BPGC moves noticeably between runs.

All values are in `results/metrics/all_methods_comparison.csv`, `stgrsc_ablation_common.csv`, `graph_checks_common.csv` and `reconciliation_refit_vs_saved.csv`.

### Hierarchical (Ward)


`notebooks/04_ward.ipynb`. Ward linkage on the 244 x 17 z-scored feature table,
cut at every k from 2 to 10.

**k = 6.** Chosen from the dendrogram and the cluster contents, not from
silhouette alone. The largest merge gaps are at k=2 (12.9) and k=3 (10.5), but
both merge away a small group that is substantively distinct. Silhouette also
peaks at k=6 (0.2785). Stability over 100 resamples of 80% of rows is ARI 0.762
(sd 0.120), against 0.771 at k=5 and 0.706 at k=7, so k=6 sits on a plateau.

| Cluster | Rows | Day pattern | Reading |
|---|---|---|---|
| 1 | 83 | Leaves in the morning, returns in the evening | Residential origins |
| 4 | 53 | Arrives in the morning, leaves in the evening | Workplaces, higher volume |
| 0 | 44 | Flat through the day, high weekend share | Mixed, all-day |
| 2 | 40 | Strongest morning arrival, low volume | Workplaces, smaller |
| 3 | 18 | Late-night and early-morning arrivals | Airport pattern |
| 5 | 6 | Highest volume, 39% of entries after 20:00 | Major visitor destinations |

Against the 12 validation labels in `results/hand_labels.csv`: Airport Terminal 3
falls alone in cluster 3, both shopping malls fall together in cluster 0, and
Stadium falls in the residential cluster. Transfer hubs and "mixed" split across
clusters, which is expected since neither is a behavioural category.

Eleven of the twelve labelled stations keep the same cluster in all five windows.
The exception is EXPO, which is in the visitor-destination cluster for W21/22 and
elsewhere for W24/25. W21/22 covers September 2021 to February 2022; Expo 2020
Dubai ran from October 2021 to March 2022.

**Limitations.** Silhouette of 0.2785 is weak in absolute terms, so the clusters
overlap more than they separate. The EXPO result is one station in two windows,
so it is a single observation rather than a trend.

Outputs: `results/labels/ward.parquet`, `results/metrics/ward_k_sweep.csv`,
`ward_cluster_profiles.csv`, `ward_stability.csv`, `ward_vs_hand_labels.csv`,
and four figures under `figures/ward_*.png`.


## Running it

### Python setup

```bash
python -m venv .venv
.venv/Scripts/activate            # Windows Git Bash; on Mac or Linux: source .venv/bin/activate
pip install -r requirements.txt
```

### Get the raw data

```bash
python scripts/download_parts.py --parts 1 2 300 586 900 1186 1500 1786 2100 2386
```

The stations, lines and official summary files are downloaded from Data Dubai by hand into `data/raw/`.

### Read the feature table for modelling (from S3)

Models read the feature table directly from S3, where Athena writes it. Teammates first set up AWS access (`docs/TEAM_SETUP.md`), then:

```python
import awswrangler as wr, boto3
session = boto3.Session(region_name="ap-south-1")
account = session.client("sts").get_caller_identity()["Account"]
df = wr.s3.read_parquet(f"s3://dubai-metro-profiling-{account}/curated/features/", boto3_session=session)
keys = ["win", "location_id", "station", "timed_taps", "check_ins", "check_outs"]
X = df.drop(columns=keys).to_numpy()   # 244 x 17, already z-scored
```

`notebooks/03_kmeans_example.ipynb` shows the full pattern: read from S3, fit, save labels, evaluate. `results/features/` holds a copy exported by `pipeline/export_features.sh`, kept for reference and offline checks.

### Cross-check locally (needs data/raw/)

```bash
python src/build_features.py
```

It prints `10 parts, 3,340,959 taps, 245 station-windows, 244 kept, 1 removed, 17 features`.

### Run the AWS pipeline

Teammates: first follow `docs/TEAM_SETUP.md`, then:

```bash
export AWS_PROFILE=data-mining
bash pipeline/run_all.sh                    # rebuilds every table, ends with 13 PASS checks
bash pipeline/export_features.sh            # downloads the features into results/features/
```

Only the project owner runs `infra/` and `pipeline/upload_raw.sh`.

## Working together

- One branch per person; merge into `main` through a pull request reviewed by one other member.
- Never commit `data/`, `infra/config.local.sh`, or any AWS keys or passwords.
- File names and columns in `results/features/` are the contract between stages. Change them only after telling the group.

## Known limitations

- The study runs from Nov 2017 to Feb 2025. 2023 has no tap times, and no window covers the COVID period.
- Friday behaviour changes across windows after the 2022 weekend change, which can look like a station changing type.
- The station renames are not yet confirmed against RTA.
- The data is a sample: about 5 timed taps per 1,000 riders in W24/25. Station shares still match the official monthly counts closely (correlation 0.998 across 47 stations).
