# Top 1,000 Global TikTok Creators & Engagement Metrics Dataset

> Structured rankings and engagement benchmarks of the top 1,000 TikTok influencers — ZSTD Parquet + live TikTok refresh script.

[![Rows](https://img.shields.io/badge/rows-1,000-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,000` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/top-1000-tiktok-creators-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `top_1000_tiktokers.parquet` | 1,000 | 0.04 MB | [Download Parquet](https://github.com/everyinfra/top-1000-tiktok-creators-dataset/releases |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `top_1000_tiktokers.parquet` | 1,000 | 0.04 MB | Rank, Username, Tiktok Link, Name, Subscribers Count |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/top-1000-tiktok-creators-dataset/releases/download/v2026.12/top_1000_tiktokers.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("top_1000_tiktokers.parquet")
```

## Schema Preview (`top_1000_tiktokers.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Rank` | `VARCHAR` |
| `Username` | `VARCHAR` |
| `Tiktok Link` | `VARCHAR` |
| `Name` | `VARCHAR` |
| `Subscribers Count` | `VARCHAR` |
| `Views. Avg` | `VARCHAR` |
| `Likes. Avg` | `VARCHAR` |
| `Comments. Avg` | `VARCHAR` |
| `Shares. Avg` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Fetch live TikTok profiles, video stats, comments, and shop metrics via EveryInfra API.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-tiktok-a&utm_source=github&utm_medium=dataset&utm_campaign=top-1000-tiktok-creators-dataset
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset syedjaferk/top-1000-tiktokers and original public platform records) and enriched with reproducible refresh tooling._
