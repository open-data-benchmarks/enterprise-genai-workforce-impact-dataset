# Enterprise GenAI Adoption & Workforce Impact Dataset

> Enterprise generative AI deployment metrics and workforce productivity/automation impacts — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-100,000-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`100,000` total rows, `1.7 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/enterprise-genai-workforce-impact-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `Enterprise_GenAI_Adoption_Impact.parquet` | 100,000 | 1.67 MB | [Download Parquet](https://github.com/open-data-benchmarks/enterprise-genai-workforce-impa |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `Enterprise_GenAI_Adoption_Impact.parquet` | 100,000 | 1.67 MB | Company Name, Industry, Country, GenAI Tool, Adoption Year |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/enterprise-genai-workforce-impact-dataset/releases/download/v2026.12/Enterprise_GenAI_Adoption_Impact.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("Enterprise_GenAI_Adoption_Impact.parquet")
```

## Schema Preview (`Enterprise_GenAI_Adoption_Impact.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Company Name` | `VARCHAR` |
| `Industry` | `VARCHAR` |
| `Country` | `VARCHAR` |
| `GenAI Tool` | `VARCHAR` |
| `Adoption Year` | `VARCHAR` |
| `Number of Employees Impacted` | `VARCHAR` |
| `New Roles Created` | `VARCHAR` |
| `Training Hours Provided` | `VARCHAR` |
| `Productivity Change (%)` | `VARCHAR` |
| `Employee Sentiment` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-genaiwf-d&utm_source=github&utm_medium=dataset&utm_campaign=enterprise-genai-workforce-impact-dataset) for structured `linkedin` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset tfisthis/enterprise-genai-adoption-and-workforce-impact-data and original public platform records) and enriched with reproducible refresh tooling._
