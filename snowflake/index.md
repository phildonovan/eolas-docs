# eolas in Snowflake

There are two ways to get eolas into Snowflake. On Enterprise, we share our tables straight into your account as a zero-copy data share. On Pro and Team, you download bulk files and load them yourself.

______________________________________________________________________

## 1. Data share (Enterprise)

A Snowflake data share gives your account read access to eolas tables in place. Nothing is copied, you pay no storage for it, and the tables update when our pipelines run.

1. Send us your Snowflake account locator and region (email [phil@eolas.nz](mailto:phil@eolas.nz)).
1. We add your account to the share.
1. Create a database from it:

```
-- Once we've added your account to the share
CREATE DATABASE eolas
  FROM SHARE <provider_account>.<share_name>;
SELECT *
  FROM eolas.treasury.treasury_fiscal_spending
  LIMIT 10;
```

Schemas in that database follow the eolas namespace names (`treasury`, `stats_nz`, `rbnz`, and so on). Table names match the dataset names, so the `treasury_fiscal_spending` example above is a real table. A direct share works when your Snowflake account is in the same region as ours. If you are in another region or on another cloud, say so when you write: that needs a listing rather than a direct share.

dbt users can point a source straight at the `eolas` database.

______________________________________________________________________

## 2. Bulk files (Pro, Team, Enterprise)

Easy integration with Snowflake: download the official datasets the licence allows, as Parquet, CSV.gz or GeoParquet, then load them into a Snowflake database you already run. The `COPY INTO` lines on this page are illustrative load steps, not an eolas endpoint.

Pro, Team and Enterprise can download those bulk files. Enterprise includes help to set this up and keep it refreshed. Typical entry is $500 a month incl. GST. See [For enterprise](https://eolas.nz/for-enterprise) on the main site, or the [bulk downloads](https://docs.eolas.nz/bulk-downloads/index.md) guide for the API.

The same files can be loaded into Postgres. For CSV.gz, a standard `COPY` is enough. That worked example is on [For enterprise](https://eolas.nz/for-enterprise) as well.

### Download a bulk file

The endpoint is `GET https://api.eolas.nz/v1/bulk/{namespace}/{table}`. This example uses `treasury/treasury_fiscal_spending`, which is CC BY 4.0. Do not use an OECD table as a bulk example: those stay on the query API.

**Python**

```
from eolas_data import Client

client = Client("your_key")
client.download_bulk(
    "treasury_fiscal_spending",
    path="treasury_fiscal_spending.parquet",
)
```

**curl**

```
curl -H "X-API-Key: $EOLAS_API_KEY" -L \
  -o treasury_fiscal_spending.parquet \
  "https://api.eolas.nz/v1/bulk/treasury/treasury_fiscal_spending?freshness=current&format=parquet"
```

You can also request `format=csv_gz` or `format=geoparquet` where the dataset supports it. Bulk downloads need a Pro, Team or Enterprise key. Trial and Free keys get `402`. If the licence does not allow redistribution, the response is `403`. See [Bulk downloads](https://docs.eolas.nz/bulk-downloads/index.md) and [AGENTS.md](https://docs.eolas.nz/AGENTS/index.md) for the plan and licence rules.

### Load the file into Snowflake

Put the Parquet file in a Snowflake stage you already use, then load it into a table you own. These statements are illustrative:

```
-- Illustrative: after that Parquet file is in a Snowflake stage
COPY INTO eolas.treasury_fiscal_spending
  FROM @eolas_stage/treasury_fiscal_spending.parquet
  FILE_FORMAT = (TYPE = PARQUET)
  MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;
```

Name the database, schema, table and stage to suit your warehouse. We'll help you set this up and keep it refreshed on Enterprise.

For a gzipped CSV, you can load into Postgres instead:

```
-- Illustrative: load the gzipped CSV into Postgres
COPY treasury_fiscal_spending
  FROM PROGRAM 'gzip -dc treasury_fiscal_spending.csv.gz'
  CSV HEADER;
```

dbt users: after the load, point a source at the database you loaded into and reference those tables in models. The site [integrations guide](https://eolas.nz/integrations#snowflake) has the same pattern.

______________________________________________________________________

## Licence and attribution

OECD and some other sources stay on the query API; they cannot be bulk-downloaded, and they are not on the share. RBNZ tables that can be downloaded follow RBNZ's terms, not CC BY. Keep the NOTICE file with the data.

On the share, the same per-table credits are in `eolas.eolas_meta.attributions` (`source`, `licence`, `attribution_text`, `source_url`).

Bulk artifacts include a `NOTICE.txt` sidecar with the citation wording. The live API carries the same wording in response headers:

- `X-Eolas-Attribution`: the ready-made credit string; use this verbatim
- `X-Eolas-Source`, `X-Eolas-Licence`, `X-Eolas-Source-URL`, `X-Eolas-Namespace`

JSON clients can pass `?envelope=1` to receive `{"data_sources":[{...}], "data":[...]}` in the body. Dataset metadata (`GET /v1/datasets/{name}`) also exposes `source`, `licence`, `attribution_text` and `source_url`. See [Getting started §5](https://docs.eolas.nz/quickstart/#5-attribution-and-provenance).

______________________________________________________________________

## Freshness

Each bulk request can ask for the `current` snapshot (the file of the latest snapshot eolas has built) or a `monthly` snapshot when you need a stable file. On the [dataset pages](https://eolas.nz/datasets), **Last updated** is `last_refreshed_at` (when eolas last wrote the table) and **Latest observation** is `data_max_date`. `refresh_cadence` is how often the source publishes. Those fields are defined in [Freshness](https://docs.eolas.nz/freshness/index.md). The [status page](https://eolas.nz/status) shows when each pipeline last ran successfully.

Shared tables are refreshed by our pipelines, so there is nothing to schedule on your side.

On Enterprise we will help you schedule a refresh of the copy in your warehouse. The client method is `sync_bulk` / `eolas sync`.

______________________________________________________________________

## Talk to us

Questions, a custom dataset request, or help loading the files into Snowflake or Postgres: email [phil@eolas.nz](mailto:phil@eolas.nz), usually within one working day. Enterprise is custom, from $500 a month incl. GST. More detail is on [eolas.nz/for-enterprise](https://eolas.nz/for-enterprise).
