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
| **Read-only** | Bucketeer refuses every write on this server (upload, move, delete) — see [Read-only servers](#read-only-servers) |

After saving, a **Save & Test** option verifies the connection by listing buckets before confirming.

Server credentials are stored encrypted in `~/.bucketeer/servers.json`.

## Read-only servers

What a server allows is defined by the permissions of its access key. It is easy, though, to enter a key that has more rights than intended — for example a key with write access for a server that should only be browsed. Ticking **Read-only** in the server configuration adds a safeguard in Bucketeer itself, independent of the key:

- **Blocked:** upload, move and delete of single objects, the batch move/delete on the selection page, and undoing a move in the Action History.
- **Still possible:** searching, filtering, download (incl. ZIP), preview, object tags, snapshots, key check and the read-only REST API.
- When you open one of the blocked dialogs for a read-only server, it shows a message and its confirm button stays disabled, so the action is cancelled before anything is sent to S3. The server enforces the same rule as well — nothing is written and no entry is added to the Action History.
- The server list on the Configuration page shows the setting in the **Read-only** column.

The flag is stored in `~/.bucketeer/servers.json` (`"readOnly": true`); servers saved before the option existed are writable.
