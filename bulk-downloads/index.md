# Bulk downloads

Download a whole dataset as a single file (Parquet, gzipped CSV, or GeoParquet) — no per-request row caps, no pagination, no client-side stitching.

The endpoint is `/v1/bulk/{namespace}/{table}` on `api.eolas.nz`. `?freshness=` chooses which stored file you get. What the dates on a dataset mean is in [Freshness](https://docs.eolas.nz/freshness/index.md).

______________________________________________________________________

## The easy path — `client.get()` / `eolas_get()` are now smart

`client.get()` and `eolas_get()` are now smart entry points: they automatically route large or geospatial datasets through the cache+sync path, with no code change needed. The 15-minute `client.get("nz_parcels")` call is now a seconds-fast cached GeoParquet read.

**How the routing works:**

- If you pass any slice argument (`start=`, `end=`, `limit=`) the live API is always used — a whole-file cache cannot serve a filtered subset.
- Otherwise the client calls `info(name)` to check the dataset's `bulk_export_class`, `geometry_type`, and `row_count_at_last_refresh`. Datasets that are bulk-eligible AND (geospatial OR >100k rows) are routed through the cache+sync path.
- Licence-restricted datasets (OECD etc., `bulk_export_class="none"`) always go live regardless of size.

When the client first auto-routes a dataset through the cache path it prints a one-time message explaining what happened:

```
INFO  eolas_data: auto-routing 'nz_parcels' through cache+sync (large/geo dataset).
                  Cache lives at ~/.cache/eolas/. Use mode='live' to override.
```

### Python

```
from eolas_data import Client

client = Client("your_api_key")

# Smart default: nz_parcels auto-routes to cache+sync — first call downloads
# from CDN, subsequent calls in any session return in <1 s.
gdf = client.get("nz_parcels")          # geopandas.GeoDataFrame
df  = client.get("nz_cpi")             # pd.DataFrame (small → stays live)

# Source-specific helpers inherit smart routing automatically:
gdf = client.linz("nz_parcels")        # also auto-routes
```

**Escape hatches when you need explicit control:**

```
# Force the live Iceberg scan — useful for freshest data, OECD-restricted sources,
# or small slices (e.g. with limit=/start=/end=).
# Refused with 413 if the dataset is large/geo and you don't pass a filter.
gdf = client.get("nz_parcels", mode="live")

# Force the cache+sync path explicitly (same as get_local)
gdf = client.get("nz_parcels", mode="cached")

# get_local() is the explicit alias for mode="cached" — useful when you want
# to be unambiguous in a script or when cache_dir / format matter:
gdf = client.get_local("nz_parcels")
gdf = client.get_local("nz_parcels", cache_dir="/data/eolas", freshness="monthly")
```

`format` auto-detects from metadata (geo → geoparquet, else parquet). By default files cache at `~/.cache/eolas/`. For reproducible pipelines, set up a library — see [Authentication → Library](https://docs.eolas.nz/authentication/#library-where-your-data-files-live). Exceptions from the bulk endpoint (`BulkLicenceRestricted`, `BulkUpgradeRequired`, `BulkNotYetAvailable`) propagate unchanged.

A **download progress bar** is shown automatically in interactive sessions (terminal or VSCode notebook) so 1 GB+ files are never silent. Pass `progress=False` / `progress = FALSE` to suppress it in scripts, or set `EOLAS_NO_PROGRESS=1` in the environment for a global CI-friendly escape hatch.

### R

```
library(eolas)
eolas_key("your_key")

# Smart default: auto-routes to cache+sync for large/geo datasets
gdf <- eolas_get("nz_parcels")         # sf object
df  <- eolas_get("nz_cpi")             # data.frame (small → stays live)

# Source-specific helpers inherit smart routing:
gdf <- eolas_get_linz("nz_parcels")   # also auto-routes
```

**Escape hatches:**

```
# Force the live Iceberg scan — useful for freshest data, OECD-restricted sources,
# or small slices (e.g. with limit/start/end).
# Refused with 413 if the dataset is large/geo and you don't pass a filter.
gdf <- eolas_get("nz_parcels", mode = "live")

# Force cache+sync (same as eolas_get_local)
gdf <- eolas_get("nz_parcels", mode = "cached")

# eolas_get_local() is the explicit alias — useful when cache_dir / format matter:
gdf <- eolas_get_local("nz_parcels")
df  <- eolas_get_local("nz_cpi", cache_dir = "/data/eolas", format = "csv_gz")
```

See the [Python reference](https://docs.eolas.nz/python/reference/index.md) and [R reference](https://docs.eolas.nz/r/reference/index.md) for the full parameter list.

______________________________________________________________________

## When to use bulk vs the live API

| You want…                                           | Use                                                                                                                                                                              |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A few hundred or thousand recent rows               | `/v1/datasets/{name}/data` (filterable, JSON/CSV/Arrow/Parquet)                                                                                                                  |
| **The full dataset as one file**                    | **`/v1/bulk/{ns}/{table}`** (this page)                                                                                                                                          |
| The data loaded into your own Snowflake or Postgres | Bulk files, then an illustrative `COPY INTO` or `COPY`. See [eolas in Snowflake](https://docs.eolas.nz/snowflake/index.md) and [For enterprise](https://eolas.nz/for-enterprise) |

The live `/data` endpoint is capped on the Pro trial (50,000 rows/request). Pro, Team, and Enterprise are uncapped. For multi-million-row geospatial datasets like LINZ parcels, the bulk endpoint is the right tool — it serves a file a background job has already built. The Pro trial does not include bulk downloads.

______________________________________________________________________

## Tiers

The bulk path has **two axes**: licence (set per dataset, not by you) and which snapshot file you ask for (`?freshness=`).

### Licence axis

Each dataset's licence determines whether bulk is permitted at all:

- **CC-BY-licensed datasets** (the vast majority — Stats NZ, LINZ, MBIE, NZ Treasury, councils, etc.) and **RBNZ** (under its own [terms of use](https://www.rbnz.govt.nz/about-our-site/terms-of-use)): bulk download permitted, subject to attribution.
- **Non-CC-BY datasets** (notably **OECD**, which we serve under terms that prohibit commercial redistribution): bulk returns **403**. Query the data via the live `/data` endpoint instead.

On the [dataset browse page](https://eolas.nz/datasets), look for the green **"Bulk download"** badge (eligible) vs the slate **"Query-only (licence)"** badge (restricted).

### What `?freshness=` means

`freshness` picks the file. It leaves the dates inside that file alone. Last updated and latest observation are defined in [Freshness](https://docs.eolas.nz/freshness/index.md).

| You pass                             | What you get                                                                                                                                                                                                                                                                                                                             | Example                                                                                                         |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `current`, or you omit the parameter | The file of the latest Iceberg snapshot eolas has built for this table. Pro, Team, and Enterprise are the plans that can download it. Omitting the parameter **302**-redirects to `?freshness=current`. If that file is not built yet and a stored file exists, the API redirects to `monthly` and sets `X-Freshness-Fallback: monthly`. | `treasury_fiscal_spending?freshness=current` is the newest built copy of that Treasury table.                   |
| `monthly`                            | The latest file already stored for this dataset. Another download stays on that file until a newer stored file replaces it.                                                                                                                                                                                                              | `treasury_fiscal_spending?freshness=monthly` keeps a script on the stored file, so a rerun sees the same bytes. |

A Pro trial key cannot download either file. The response is **402**, with a link to /pricing. Use the live API instead (up to 50,000 rows per request, up to 1,000 requests).

Enterprise downloads the same `current` or `monthly` file as Pro. The plan adds help to load that file into a Snowflake or Postgres database you already run, and to keep the copy refreshed.

______________________________________________________________________

## Formats

| Format                | Query                | Best for                                                                   |
| --------------------- | -------------------- | -------------------------------------------------------------------------- |
| **Parquet** (default) | `?format=parquet`    | Pandas, DuckDB, Polars, Spark — fastest read, best compression             |
| **gzipped CSV**       | `?format=csv_gz`     | Excel, anything that doesn't speak Parquet                                 |
| **GeoParquet**        | `?format=geoparquet` | QGIS, GeoPandas, DuckDB-spatial — only available on datasets with geometry |

GeoParquet output uses **OGC:CRS84** (WGS84 longitude/latitude) and the GeoParquet 1.0.0 metadata spec — every reader that supports the spec will pick it up natively.

______________________________________________________________________

## Examples

### curl

```
# Pro: current snapshot of NZ Treasury fiscal spending as Parquet
curl -H "X-API-Key: vs_..." \
  -o treasury_fiscal_spending.parquet \
  "https://api.eolas.nz/v1/bulk/treasury/treasury_fiscal_spending?freshness=current&format=parquet"

# Pro: monthly snapshot as gzipped CSV, when you pass freshness=monthly
curl -H "X-API-Key: vs_..." \
  -o treasury_fiscal_spending.csv.gz \
  "https://api.eolas.nz/v1/bulk/treasury/treasury_fiscal_spending?freshness=monthly&format=csv_gz"

# GeoParquet for a Stats NZ Geo layer
curl -H "X-API-Key: vs_..." \
  -o ta2023.geo.parquet \
  "https://api.eolas.nz/v1/bulk/statsnz_geo/territorial_authority_2023?freshness=current&format=geoparquet"
```

If you omit `?freshness=`, a Pro, Team, or Enterprise key gets the current snapshot and the API **302-redirects** to the canonical URL. Curl follows by default with `-L`. The Pro trial has no bulk downloads.

### Python (pandas)

```
import pandas as pd
import requests

headers = {"X-API-Key": "vs_..."}
url = "https://api.eolas.nz/v1/bulk/treasury/treasury_fiscal_spending?freshness=current"
# pandas can read remote Parquet directly, but we route through requests
# so the API key header is included.
r = requests.get(url, headers=headers, allow_redirects=True)
r.raise_for_status()
df = pd.read_parquet(io.BytesIO(r.content))
print(df.shape, df.columns.tolist())
```

### Python (GeoPandas — for geo datasets)

```
import io
import geopandas as gpd
import requests

headers = {"X-API-Key": "vs_..."}
url = ("https://api.eolas.nz/v1/bulk/statsnz_geo/territorial_authority_2023"
       "?freshness=current&format=geoparquet")
r = requests.get(url, headers=headers, allow_redirects=True)
r.raise_for_status()
gdf = gpd.read_parquet(io.BytesIO(r.content))
print(gdf.crs)         # OGC:CRS84 (WGS84 lon/lat)
print(gdf.geometry.iloc[0].geom_type)
```

### DuckDB (read Parquet directly via HTTP)

```
-- DuckDB can read remote Parquet without downloading first, but it can't
-- send a custom header. Easiest: download with curl, then query the local file.
INSTALL httpfs; LOAD httpfs;
SELECT count(*) FROM read_parquet('treasury_fiscal_spending.parquet');
```

### Browser

On any [dataset page](https://eolas.nz/datasets), if you're logged in, click the **Parquet** / **CSV.gz** / **GeoParquet** download buttons in the header. Same gate as the API — the Pro trial has no bulk downloads; Pro, Team, and Enterprise get the current snapshot.

______________________________________________________________________

## Keeping a downloaded file in sync

After the first download, call `sync_bulk` / `eolas_sync_bulk` / `eolas sync` instead of `download_bulk` on subsequent runs. A HEAD request (~200 bytes) checks the server's `X-Snapshot-Version` header; if the local sidecar records the same snapshot, no data is transferred.

### Python

```
from eolas_data import Client

client = Client("your_api_key")

r = client.sync_bulk("nz_cpi", path="nz_cpi.parquet")
# r.status is "downloaded" (first run), "updated" (new snapshot), or "unchanged"
# r.bytes_downloaded is 0 when unchanged
print(r.status, r.current_snapshot_id)
```

### R

```
library(eolas)
eolas_key("your_key")

r <- eolas_sync_bulk("nz_cpi", path = "nz_cpi.parquet")
# r$status: "downloaded" | "updated" | "unchanged"
# r$bytes_downloaded: 0 when unchanged
message(r$status, " — snapshot: ", r$current_snapshot_id)
```

### CLI (one-shot or watch loop)

```
# Single check
eolas sync nz_cpi --out ~/data/nz_cpi.parquet

# Foreground loop — polls every hour, exits on Ctrl-C
eolas sync nz_cpi --watch hourly --out ~/data/nz_cpi.parquet
```

The sidecar `<path>.eolas-meta.json` (written automatically) contains the snapshot id, download timestamp, format, and source URL. It is safe to delete — the next call will treat it as a first download. See the [Python reference](https://docs.eolas.nz/python/reference/index.md) and [R reference](https://docs.eolas.nz/r/reference/index.md) pages for the full `sync_bulk` API.

______________________________________________________________________

## What you get in the download

Each stored object is named `{namespace}__{table}@{snapshot_id}.{ext}`. The snapshot id is the Iceberg snapshot the file was generated from, so a new write gets a new object name. The URL you call stays `/v1/bulk/{namespace}/{table}?freshness=...`. The snapshot id of the file you received is the `X-Snapshot-Version` header.

Each bulk download also includes:

1. **A `NOTICE.txt` sidecar** in the eolas-bulk S3 bucket (also retrievable at `{namespace}/{namespace}__{table}@{snapshot_id}.NOTICE.txt`). Contains the source, licence, source URL, snapshot version, "data as of" date, and the attribution clause.
1. **File-level metadata** embedded in the Parquet/GeoParquet (key-value `geo` block for GeoParquet, standard Parquet metadata for the rest).

The `NOTICE` file **must travel with the data** if you redistribute it — that's how the CC-BY attribution obligation is satisfied. See [Terms §5](https://eolas.nz/terms#bulk).

______________________________________________________________________

## Caching, freshness, and refresh

- **`current`** is the file of the live Iceberg snapshot. A background job builds it. The download does not build the file during the request. If the file is missing, the API redirects to the monthly file when one exists.
- **`monthly`** is the latest file already stored for that dataset and format. It stays in place until a newer stored file replaces it.
- The download URL does not include the snapshot id. The response is `Cache-Control: private, no-cache`. **`X-Snapshot-Version`** is the Iceberg snapshot you received. Pin that header when a script must stay on one snapshot.

______________________________________________________________________

## Rate limits

| Layer                   | Limit                                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| App-level request quota | Pro trial: up to 1,000 `/data` requests, and no bulk downloads. Pro, Team, and Enterprise: unlimited. |
| Per-IP at the edge      | 5 req per 10 s (Cloudflare zone rule). Bursty downloads get a 10 s 429; spread requests if scripting. |

If you're systematically pulling many datasets, space requests by ~2 s and you'll never trip the per-IP rule.

______________________________________________________________________

## Redistribution

You may redistribute bulk-downloaded files — including in commercial work and on paid platforms — **provided the `NOTICE.txt` sidecar continues to travel with the data**. Removing or altering it breaches the upstream CC-BY licence (not just our terms).

OECD and other non-CC-BY datasets are excluded from bulk; do not attempt to reconstruct them via repeated `/v1/data` calls — that's a breach of our [acceptable use](https://eolas.nz/terms) and the upstream licence.

Full terms: [eolas.nz/terms §5](https://eolas.nz/terms#bulk).
