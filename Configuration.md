# Configuration

This page covers the application-level settings of Bucketeer. S3 server entries are managed separately — see [S3 Server Configuration](S3-Server-Configuration).

## Application settings (dialog)

The **Settings** dialog — opened from the gear icon in the header on every page — groups the user-editable options into blocks by topic:

- **Query**
  - **Results per page** – pagination size for result sets (min 10, max 1000, default 100)
  - **Max objects per query** – stops fetching after this many objects (`0` = unlimited); the status line shows an amber "limit reached" hint when the limit is hit
- **History**
  - **History size (entries)** – max entries in the search history (`0` = disabled, default 50)
  - **Filter history size (entries)** – max entries in the filter history (default 20)
- **Snapshots**
  - **Snapshot retention (days)** – snapshots older than this are automatically deleted (`0` = never delete, default 30)
- **Timezone**
  - **Timezone** – used for displaying timestamps and for interpreting the date filters (default: system timezone)
- **Upload**
  - **Max file size (MB)** – maximum size of a single uploaded file (default 100)
  - **Max request size (MB)** – maximum total size of an upload request (default 500)
- **DuckDB**
  - **Enable DuckDB Quack remote SQL access** – lets another DuckDB process (e.g. the CLI in a terminal) query the cached search results over localhost (default: off, see [DuckDB Quack](#duckdb-quack-remote-sql-access))
- **Scan**
  - **Max prefixes per scan** – page size for the bucket prefix scan (min 10, max 5000, default 200)
  - **Max scan depth (levels)** – how many levels below a bucket can be scanned (min 1, max 50, default 10)

Settings that require no server state (page size, history sizes) are stored in the browser's `localStorage`. The server-side settings (retention, timezone, upload limits) are persisted in `~/.bucketeer/settings.json`. This is also true for the scan options: the scan page size and max depth live per browser.

## Scan limits

The scan page size and depth are additionally **capped server-side** via `application.yml`:

```yaml
bucketeer:
  scan:
    max-prefixes: 200   # hard ceiling for prefixes per scan level (0 = no cap)
    max-depth: 10       # hard ceiling for scan levels below a bucket (0 = no cap)
```

The values requested by the browser are clamped to these ceilings, so a single running server can enforce consistent limits even across different browser settings. With `0` the cap is disabled — the browser value applies (if the browser also sends `0`, the default of 200 prefixes / 10 levels is used).

## Search performance

Bucketeer decides per query whether listing is worth parallelizing. After a cheap common-prefix scan (one `ListObjectsV2` call with delimiter `/`) it lists a bucket with **zero or one** top-level prefix sequentially (exactly like older versions), and a bucket with **more than one** prefix in parallel: one producer walks the level, and up to `bucketeer.query.parallelism` worker threads list each common prefix recursively. The result pages are merged on a single thread, so the result set is identical to sequential listing — only faster.

```yaml
bucketeer:
  query:
    parallelism: 4   # worker threads for parallel listing (default 4)
```

Set it to `1` or `0` to force sequential listing for every bucket (parallel listing is only used for values `>= 2`). The number of workers is additionally capped at 32.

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

Bucketeer encrypts S3 credentials at rest. The encryption key is resolved in this order:

1. **Environment variable** `BUCKETEER_ENCRYPTION_KEY` – use this for production or shared deployments
2. **Key file** `~/.bucketeer/encryption.key` – auto-loaded if present
3. **Auto-generated** – on first run, a random 256-bit key is generated and saved to `~/.bucketeer/encryption.key`

The auto-generated key means zero configuration for personal use. For production, set the environment variable:

```bash
export BUCKETEER_ENCRYPTION_KEY=your-secret-key
java -jar target/bucketeer-0.8.4.jar
```

> **Warning:** if the key changes or is lost, existing credentials in `~/.bucketeer/servers.json` can no longer be decrypted. Re-enter server credentials via the Configuration page in that case.
