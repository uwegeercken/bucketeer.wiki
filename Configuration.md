# Configuration

This page covers the application-level settings of Bucketeer. S3 server entries are managed separately — see [S3 Server Configuration](S3-Server-Configuration). Every value can also be set at startup as an environment variable — see [Environment Variables](Environment-Variables).

## Application settings (dialog)

The **Settings** dialog — opened from the gear icon in the header on every page — groups the user-editable options into blocks by topic:

- **Query**
  - **Results per page** – pagination size for result sets (min 10, max 1000, default 100)
  - **Max objects per query** – stops fetching after this many objects (`0` = unlimited); the status line shows an amber "limit reached" hint when the limit is hit
  - **Parallel listing threads** – worker threads used for parallel listing (server-side, `0` or `1` = always sequential, max 32, default 4, see [Search performance](#search-performance))
  - **Prefix analysis samples** – samples used to measure the object distribution before a query picks its listing strategy (server-side, `1`–`64`, default 8, see [Parallel Listing](Parallel-Listing))
- **History**
  - **History size (entries)** – max entries in the search history (`0` = disabled, default 50)
  - **Filter history size (entries)** – max entries in the filter history (default 20)
- **Snapshots**
  - **Snapshot retention (days)** – snapshots older than this are automatically deleted (`0` = never delete, default 30)
- **Display**
  - **Size unit** – KB, MB or GB for the size filters, the size column of the results and the key check, and the size filters shown in the selection (default KB, stored per browser)
  - **Timezone** – used for displaying timestamps and for interpreting the date filters (default: system timezone)
- **Upload**
  - **Max file size (MB)** – maximum size of a single uploaded file (default 100)
  - **Max request size (MB)** – maximum total size of an upload request (default 500)
- **DuckDB**
  - **Enable DuckDB Quack remote SQL access** – lets another DuckDB process (e.g. the CLI in a terminal) query the cached search results over localhost (default: off, see [DuckDB Quack](#duckdb-quack-remote-sql-access))
- **Scan**
  - **Max prefixes per scan** – page size for the bucket prefix scan (min 10, max 5000, default 200)
  - **Max scan depth (levels)** – how many levels below a bucket can be scanned (min 1, max 50, default 10)

Settings that require no server state (page size, history sizes, size unit) are stored in the browser's `localStorage`. The server-side settings (retention, timezone, upload limits, DuckDB Quack, parallel listing threads, prefix analysis samples) are persisted in `~/.bucketeer/settings.json`. This is also true for the scan options: the scan page size and max depth live per browser.

## Scan limits

The scan page size and depth are additionally **capped server-side** via `application.yml`:

```yaml
bucketeer:
  scan:
    max-prefixes: 200   # hard ceiling for prefixes per scan level (0 = no cap)
    max-depth: 10       # hard ceiling for scan levels below a bucket (0 = no cap)
```

The values requested by the browser are clamped to these ceilings, so a single running server can enforce consistent limits even across different browser settings. With `0` the cap is disabled — the browser value applies (if the browser also sends `0`, the default of 200 prefixes / 10 levels is used). Both ceilings are also settable as `BUCKETEER_SCAN_MAX_PREFIXES` and `BUCKETEER_SCAN_MAX_DEPTH`.

## Search performance

Bucketeer decides per query whether listing is worth parallelizing. After a cheap common-prefix scan (one `ListObjectsV2` call with delimiter `/`) it samples a handful of the top-level prefixes (default 8, configurable `1`–`64` as **Prefix analysis samples**), measures how many objects each holds and estimates the round-trip counts of both listing strategys. Splitting a scope into per-prefix streams only pays off when the sub-prefixes hold roughly `1000 / worker count` objects or more; scopes with many tiny sub-prefixes stay on the single flat stream, and scopes with zero or one top-level prefix are always sequential. The result pages are merged on a single thread, so the result set is identical regardless of the strategy — only the speed differs. See [Parallel Listing](Parallel-Listing) for the full decision model, the sampling cache and the failure fallbacks.

The worker count is editable in the Settings dialog as **Parallel listing threads** (block **Query**, `0`–`32`) and stored in `~/.bucketeer/settings.json` as `queryParallelism`; the sample count is stored alongside as `querySampleSize`. Both values apply to every browser, while the two Query options above stay per browser.

```yaml
bucketeer:
  query:
    parallelism: 4   # worker threads for parallel listing (default 4)
```

`bucketeer.query.parallelism` is the **default**: it applies as long as no value has been stored in the dialog. Once saved, the dialog value wins (`queryParallelism: -1` in `settings.json` means "not set" and hands control back to the yml value), which lets a file-based or container deployment keep the yml authoritative. `querySampleSize` intentionally has no yml counterpart; `-1` resets it to the built-in default of 8.

Set the value to `1` or `0` to force sequential listing for every scope (the parallel listing and the prefix analysis are only used for values `>= 2`). The number of workers is additionally capped at 32, so values above 32 are clamped.

ZIP downloads (selection and `/api/v1/download/prefix`) use the same value for fetching the objects in parallel, but with at least 8 and at most 32 workers — a GET for a small object is bound by latency, so even a sequential listing setting (`0`/`1`) downloads with 8 workers.

## Upload limits

The user-configurable upload limits (max file size / max request size) are enforced in the upload endpoint. A hard ceiling of **2 GB** is configured at the servlet level (`application.yml` → `spring.servlet.multipart`), so the configurable values can range freely below it. Files that exceed the configured max file size are rejected with a clear message and logged to the Action History as failed uploads.

## DuckDB Quack (remote SQL access)

Bucketeer keeps the results of the last search in an in-memory DuckDB database (the `objects` table). When **DuckDB Quack** is enabled in the Settings dialog, the database is exposed over DuckDB's beta [Quack protocol](https://duckdb.org/docs/current/quack) so a second DuckDB process — e.g. the DuckDB CLI in a terminal — can query the cached results with plain SQL.

### Enabling

Tick **Enable DuckDB Quack remote SQL access** in the Settings dialog (block **DuckDB**) and save. The flag is persisted in `~/.bucketeer/settings.json` as `duckdbQuackEnabled` (default `false`):

```json
{ "duckdbQuackEnabled": true, ... }
```

The server picks the change up on the next start. Connection details are written to the server log at startup:

```
DuckDB Quack server listening on quack:localhost:9494 (token: <token>)
Connect from another DuckDB process: ATTACH 'quack:localhost:9494' AS bucketeer (TOKEN '<token>');
Query samples: FROM bucketeer.objects; FROM bucketeer.query('show tables'); FROM bucketeer.query('describe objects');
```

### Configuration (`application.yml`)

```yaml
bucketeer:
  duckdb:
    quack:
      port: 9494     # Quack listen port (localhost only)
      token: ""      # empty = a random token is generated at startup
```

Both values are also settable as `BUCKETEER_DUCKDB_QUACK_PORT` and `BUCKETEER_DUCKDB_QUACK_TOKEN`; the on/off switch itself has no variable and stays in the dialog.

- **localhost only** – the server never passes `allow_other_hostname`, so DuckDB itself refuses connections from any other host.
- **Token** – authentication is token-based. If `token` is empty, a random token is generated at startup and written to the server log together with the connect URI. Set a fixed token in `application.yml` to make the attach line stable across restarts.

### Querying from the DuckDB CLI

```bash
duckdb -c "ATTACH 'quack:localhost:9494' AS bucketeer (TOKEN '<token>'); FROM bucketeer.objects LIMIT 10;"
```

Or interactively:

```sql
ATTACH 'quack:localhost:9494' AS bucketeer (TOKEN '<token>');
FROM bucketeer.objects LIMIT 10;
FROM bucketeer.query('show tables');
FROM bucketeer.query('describe objects');
```

Quack is a **beta protocol**; function names and defaults may change between DuckDB versions. Bucketeer pins the DuckDB JDBC version in `pom.xml`, which absorbs most of these changes.

### Self-healing cache

The cached `objects` table is process-wide and lives in memory. If a Quack client **drops** the table (or any other failure leaves it missing), Bucketeer detects this and recreates the table automatically, logging an error:

```
The in-memory 'objects' table is missing - dropped by a DuckDB Quack client? Recreating the table; run a new search to refill the cache.
```

Run a new search to refill the cache. There is no UI banner for this — it is an internal recovery path only.

## Encryption key

Bucketeer encrypts S3 credentials at rest. The key is resolved from the environment variable `BUCKETEER_ENCRYPTION_KEY`, the key file `~/.bucketeer/encryption.key`, or a freshly generated 256-bit key — use the environment variable for production or shared deployments. Details and examples: [Environment Variables → Encryption key](Environment-Variables#encryption-key).
