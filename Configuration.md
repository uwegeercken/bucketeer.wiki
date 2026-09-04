# Configuration

This page covers the application-level settings of Bucketeer. S3 server entries are managed separately — see [S3 Server Configuration](S3-Server-Configuration).

## Application settings (`/settings`)

The **Settings** page (`/settings`) groups user-editable options:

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

Settings that require no server state (page size, history sizes) are stored in the browser's `localStorage`. The server-side settings (retention, timezone, upload limits) are persisted in `~/.bucketeer/settings.json`.

## Upload limits

The user-configurable upload limits (max file size / max request size) are enforced in the upload endpoint. A hard ceiling of **2 GB** is configured at the servlet level (`application.yml` → `spring.servlet.multipart`), so the configurable values can range freely below it. Files that exceed the configured max file size are rejected with a clear message and logged to the Action History as failed uploads.

## Encryption key

Bucketeer encrypts S3 credentials at rest. The encryption key is resolved in this order:

1. **Environment variable** `BUCKETEER_ENCRYPTION_KEY` – use this for production or shared deployments
2. **Key file** `~/.bucketeer/encryption.key` – auto-loaded if present
3. **Auto-generated** – on first run, a random 256-bit key is generated and saved to `~/.bucketeer/encryption.key`

The auto-generated key means zero configuration for personal use. For production, set the environment variable:

```bash
export BUCKETEER_ENCRYPTION_KEY=your-secret-key
java -jar target/bucketeer-0.7.4.jar
```

> **Warning:** if the key changes or is lost, existing credentials in `~/.bucketeer/servers.json` can no longer be decrypted. Re-enter server credentials via the Configuration page in that case.
