# S3 Server Configuration

S3 servers are managed at runtime via the **Configuration** page (`/config`). No restart is required after adding, editing or deleting a server.

Each server entry supports:

| Field | Description |
|-------|-------------|
| **Name** | Display name used in the server dropdown |
| **Endpoint** | S3-compatible endpoint URL, e.g. `http://localhost:9000` |
| **Region** | AWS region string, e.g. `us-east-1` (required but ignored by most S3-compatible servers) |
| **Access Key** | S3 access key |
| **Secret Key** | S3 secret key |
| **Verify Certificate** | Uncheck for HTTPS servers without a valid certificate (e.g. StorageGRID without cert) |
| **Timeout (seconds)** | Explicit API-call timeout for S3 requests. `0` = SDK default (no explicit timeout) |
| **Retries** | Number of retries for transient S3 errors. `0` = no retries (default 3) |

After saving, a **Save & Test** option verifies the connection by listing buckets before confirming.

Server credentials are stored encrypted in `~/.bucketeer/servers.json`.
