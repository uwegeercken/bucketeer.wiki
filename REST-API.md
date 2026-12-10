# REST API

Bucketeer exposes a small, **read-only, stateless REST API** for terminal / scripting use under `/api/v1/`. Every endpoint takes the S3 **server explicitly** — nothing depends on a browser session. This lets scripts use the centrally configured (and at-rest encrypted) S3 server credentials without ever handling them, and reuse the same prefix-template and wildcard semantics as the UI.

## Enabling the API token (optional)

By default the API is open, like the rest of the app (intended for a local single-user tool). To require authentication on `/api/v1/**`, set a token at startup:

```bash
java -jar bucketeer-<version>.jar --bucketeer.api-token=<token>
```

or via the environment:

```bash
export BUCKETEER_API_TOKEN=<token>
java -jar bucketeer-<version>.jar
```

With a token configured, every `/api/v1/` request must send:

```
Authorization: Bearer <token>
```

Requests without a valid token are answered with `401 {"error":"Unauthorized"}`. The token is a plain opaque string (not a JWT) and is never persisted; the UI is unaffected.

> **Note:** if the app is exposed beyond `localhost` (e.g. via a Docker port mapping), bind it to localhost only, e.g. `java -jar bucketeer-<version>.jar --server.address=127.0.0.1`, and keep the token secret.

## Endpoints

All responses are JSON except `resolve` (plain text) and the two download endpoints (binary). Errors use `{"error": "..."}` with an appropriate HTTP status.

### `GET /api/v1/servers`

Lists the configured S3 server names.

```bash
curl http://localhost:8444/api/v1/servers
# ["Minio Local","Minio Local 2"]
```

### `GET /api/v1/buckets?server=<name>`

Lists the buckets of the given server. Unknown server → `400`.

```bash
curl "http://localhost:8444/api/v1/buckets?server=Minio Local"
# ["bucketeer-test","logs"]
```

### `GET /api/v1/resolve?prefix=<template>&key=<key>&bucket=<bucket>`

Resolves a prefix template to the concrete S3 prefix (plain text). `key` and `bucket` are used as template inputs.

```bash
curl "http://localhost:8444/api/v1/resolve?prefix=data/{split(key,/,1)}/&key=2024/01/photo&bucket=b"
# data/2024/
```

### `GET /api/v1/validate?prefix=<template>`

Checks a prefix template for unknown functions.

```bash
curl "http://localhost:8444/api/v1/validate?prefix=data/{foo()}/"
# {"valid":false,"error":"Unknown function(s): foo"}
```

### `GET /api/v1/list?server=<name>&bucket=<bucket>&prefix=<prefix>&key=<key>&maxObjects=<n>`

Lists all live objects under the resolved prefix. The **wildcard semantics match the search UI**: a trailing `*` on `key` triggers a prefix listing (templates resolve before the wildcard is applied); with a `key` (no `*`) only the exact object is returned. Directory-marker keys (trailing `/`) are skipped.

- `maxObjects=0` (default) = unlimited; otherwise the listing stops after `n` objects.

```bash
curl "http://localhost:8444/api/v1/list?server=Minio%20Local&bucket=bucketeer-test&prefix=testdata/events/&key=shard-00/event*&maxObjects=5"
# [{"key":"testdata/events/shard-00/event1","size_bytes":123,"last_modified":"2026-09-20T12:00:00Z"}, ...]
```

### `GET /api/v1/download?server=<name>&bucket=<bucket>&key=<key>`

Streams a single object as raw bytes (`Content-Disposition: attachment`).

```bash
curl -o file.txt "http://localhost:8444/api/v1/download?server=Minio%20Local&bucket=bucketeer-test&key=testdata/events/shard-00/event1"
```

### `GET /api/v1/download/prefix?server=<name>&bucket=<bucket>&prefix=<prefix>&key=<key>&maxObjects=<n>`

Streams **all matching objects as a ZIP** (same wildcard/filter semantics as `list`). Useful for pulling a whole prefix tree into scripts.

The file is named `bucketeer-api-<yyyyMMdd_HHmmss>.zip`. Inside, every object is stored as `<zip name>/<bucket>/<full key>`, the same layout as the selection ZIP in the UI:

```
bucketeer-api-20261210_173012/
└── bucketeer-test/
    └── testdata/events/shard-00/event1
```

- Unpacking yields a single folder named like the ZIP file (without `.zip`); bucket and prefix are kept as folders below it.
- Directory keys (ending in `/`) are skipped.
- Key paths are sanitised: `\` becomes `/`; empty, `.` and `..` segments are dropped, so no entry can end up outside the ZIP's folder.

```bash
# -OJ keeps the server's file name, so it matches the folder inside
curl -OJ "http://localhost:8444/api/v1/download/prefix?server=Minio%20Local&bucket=bucketeer-test&prefix=testdata/events/"
unzip -l bucketeer-api-*.zip
```

With `curl -o <name>.zip` you choose the file name yourself. The folder inside is still `bucketeer-api-<timestamp>`.

## Design notes / limits

- **Read-only by design.** Upload, move, delete, snapshots, key check and history are intentionally *not* exposed via `/api/v1/` for now.
- Stateless: each request needs its own `server` parameter; no session, no cookies required.
- The browser-facing internal API (`/api/...`, without `v1`) remains session-based and is not part of this contract.
- Large prefixes: `list` and `download/prefix` enumerate the full result set on the server (S3 pagination) and may take a while on huge buckets; use `maxObjects` to cap the scan. Long-running downloads produce the ZIP in the response as streaming — progress is not reported.