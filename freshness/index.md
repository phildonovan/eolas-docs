# Freshness

A dataset page shows several clocks at once. They answer different questions. The same fields are on `GET /v1/datasets/{name}` and on `client.info()` / `eolas_info()`.

| On the dataset page                         | API field               | Meaning                                                                                                                                                                                                                                       |
| ------------------------------------------- | ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Last updated**, and **Pipeline last ran** | `last_refreshed_at`     | When eolas last wrote this table. ISO-8601 timestamp. The page shows the New Zealand calendar date.                                                                                                                                           |
| **Latest observation**                      | `data_max_date`         | The date of the newest data point in the table (`YYYY-MM-DD`). Omitted when the table has no time series (parcels, boundaries, and other feature tables).                                                                                     |
| **Refresh cadence**                         | `refresh_cadence`       | How often the **source** publishes (`daily`, `weekly`, `monthly`, `quarterly`, `annual`, `triennial`, `static`, and similar). This is the agency's publish cadence, as defined for `eolas.refresh_cadence`. It is not the eolas job schedule. |
| (metadata; not a separate page heading)     | `observation_frequency` | The time grain of each observation: `daily`, `monthly`, `quarterly`, `annual`, `multi-year`, and similar. `null` when the table is not a time series.                                                                                         |

`nz_cpi` is the short example. `refresh_cadence` is `monthly` (how often that source publishes) and `observation_frequency` is `quarterly` (each row is a quarter). Latest observation can sit well behind last updated: eolas can rewrite the table on a month when the newest quarter has not moved. `nz_parcels` has `last_refreshed_at` and `refresh_cadence` (`weekly`), and both `data_max_date` and `observation_frequency` are null.

How often the eolas pipeline runs is not one of these fields. The [status page](https://eolas.nz/status) shows the last successful run for each source.

## Bulk `?freshness=`

On `GET /v1/bulk/{namespace}/{table}`, `freshness` chooses which **file** you download. The rows' dates stay whatever is in that file. Allowed values are `current` and `monthly`.

| Value     | What you get                                                                                                                                                                                                                                                                                                                      |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `current` | The file of the latest Iceberg snapshot eolas has built for this table. Pro, Team, and Enterprise receive this when the parameter is omitted: the API **302**-redirects to `?freshness=current`. If that file is not built yet and a stored file exists, the API redirects to `monthly` and sets `X-Freshness-Fallback: monthly`. |
| `monthly` | The latest file already stored for this dataset. A repeat download stays on that file until a newer stored file replaces it. Pass this when a rerun should see the same bytes.                                                                                                                                                    |

A Pro trial key cannot download either file. Details, formats, and examples are on [Bulk downloads](https://docs.eolas.nz/bulk-downloads/#what-freshness-means).
