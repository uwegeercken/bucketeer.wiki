# Query & Filtering

When a search is started, Bucketeer fetches **all matching objects** from S3 by paginating through all result pages. The results are cached in an in-memory [DuckDB](https://duckdb.org/) database for the duration of the session.

Once loading is complete, the results can be filtered without additional S3 requests:

| Filter | Description |
|--------|-------------|
| **Name contains** | [Regular expression](https://duckdb.org/docs/stable/sql/functions/regular_expressions.html) match on the object key |
| **Size min / max (KB)** | Filter by object size in kilobytes. The filter compares the size rounded to two decimals — the same value shown in the **Size** column — so an object displayed as `11,43 KB` stays visible when you filter at `min 11,43` |
| **Date from / to** | Filter by last-modified date |

All timestamps are displayed in the **local timezone** — results, action history, key check and snapshots alike. The timezone can be changed on the **Settings** page (default: the system timezone); the **Date from / to** filters use the same timezone for their day boundaries.

Filters are applied instantly with a short debounce delay. Pagination (100 objects per page) is available for large result sets.

A progress indicator shows how many objects have been found while S3 pagination is still running.
