# Environment Variables

Bucketeer is configured through Spring Boot, so every property in `application.yml` can be set as an environment variable — for the jar and for the Docker/Podman image alike, since both simply start `java -jar app.jar`. This page collects the variables that are useful in practice; `application.yml` stays the annotated reference for all defaults.

The variable name is the property name in upper case, with `.` and `-` replaced by `_`:

```
bucketeer.query.parallelism  →  BUCKETEER_QUERY_PARALLELISM
server.port                  →  SERVER_PORT
bucketeer.release-date       →  BUCKETEER_RELEASE_DATE
```

## Precedence

Every property can be set in three places, in the usual Spring Boot order (highest wins):

1. **command line** — `java -jar bucketeer.jar --bucketeer.api-token=…`
2. **environment variable** — `BUCKETEER_API_TOKEN=… java -jar bucketeer.jar`
3. **`application.yml`** inside the jar

A few values are additionally maintained outside Spring, in `~/.bucketeer/settings.json` (the settings dialog):

| Setting | Can an environment variable override the dialog value? |
|---------|--------------------------------------------------------|
| Snapshot retention, timezone, upload limits, DuckDB Quack | No variable exists — these are set in the dialog only |
| Parallel listing threads | Only while unset: `BUCKETEER_QUERY_PARALLELISM` is the default that a saved dialog value replaces |
| API token, encryption key | Not dialog settings — the variable / command line argument always applies |

> **Note:** once a dialog value has been saved, `BUCKETEER_QUERY_PARALLELISM` has no effect any more — "Reset to defaults" writes the built-in default `4`. To hand control back to the yml / environment, remove `queryParallelism` from `~/.bucketeer/settings.json` or POST `{"queryParallelism": -1}` to `/api/settings`.

## Bucketeer variables

| Variable | Default | Description |
|----------|---------|-------------|
| `BUCKETEER_API_TOKEN` | *(empty)* | Bearer token required on all `/api/v1/**` requests. Empty = the terminal API stays open, like the rest of the app. Not persisted, evaluated at startup. See [REST API](REST-API). |
| `BUCKETEER_ENCRYPTION_KEY` | *(generated)* | Key used to encrypt the S3 credentials in `~/.bucketeer/servers.json`. Read directly from the environment — it has no counterpart in `application.yml`. See [Encryption key](#encryption-key). |
| `BUCKETEER_QUERY_PARALLELISM` | `4` | Worker threads for parallel listing. The listing strategy is chosen per query by a prefix analysis (see [Parallel Listing](Parallel-Listing)). `0` or `1` forces sequential listing, values above `32` are clamped. Default for the dialog field "Parallel listing threads". |
| `BUCKETEER_SCAN_MAX_PREFIXES` | `200` | Hard ceiling for prefixes per scan level, clamped to the browser's page size. `0` = no cap. |
| `BUCKETEER_SCAN_MAX_DEPTH` | `10` | Hard ceiling for scan levels below a bucket. `0` = no cap. |
| `BUCKETEER_DUCKDB_QUACK_PORT` | `9494` | Port of the local DuckDB Quack server. Only relevant while Quack is enabled in the dialog. |
| `BUCKETEER_DUCKDB_QUACK_TOKEN` | *(generated)* | Token for the Quack connection URI. Empty = a new random token on every start; set a value to keep it stable. The URI and token are written to the server log when the server starts. |
| `BUCKETEER_VERSION` | `0.9.4` | Version string shown in the footer and on `/help`. Build stamp only — changing it alters no behaviour. |
| `BUCKETEER_RELEASE_DATE` | `2026-10-04` | Release date shown next to the version. Build stamp only. |

## Spring Boot and servlet variables

These come from the framework, not from Bucketeer. They are listed because they are the ones that matter in practice.

| Variable | Default | Description |
|----------|---------|-------------|
| `SERVER_PORT` | `8444` | HTTP port |
| `SERVER_ADDRESS` | all interfaces | Address to bind to. `127.0.0.1` keeps the app on localhost — recommended when a port mapping exposes it beyond the machine. |
| `SERVER_SSL_*` | off | `SERVER_SSL_ENABLED`, `SERVER_SSL_KEY_STORE_PASSWORD`, … enable HTTPS with a keystore. Not part of Bucketeer's own configuration, but bound like every other Spring property. |
| `SPRING_SERVLET_MULTIPART_MAX_FILE_SIZE` | `2GB` | Servlet-level limit per uploaded file. The dialog's "Max file size" is the configurable limit below this ceiling. |
| `SPRING_SERVLET_MULTIPART_MAX_REQUEST_SIZE` | `2GB` | Same for a complete request, i.e. all files of a multi-file upload. |
| `LOGGING_LEVEL_<PACKAGE>` | `INFO` | Log level per package, e.g. `LOGGING_LEVEL_IO_GITHUB_UWEGERKEN_BUCKETEER=DEBUG` to see the debug messages (such as the parallel listing lines) without a rebuild. |
| `TZ` | system time zone | Time zone of the JVM. It is the default offered in the settings dialog and is used for all displayed timestamps until another zone is selected there. |
| `SPRING_CONFIG_ADDITIONAL_LOCATION` | – | Directory with an additional `application.yml`, e.g. `file:/config/`. Allows container tuning without rebuilding the image. |

## JVM and operating system

| Variable | Default | Description |
|----------|---------|-------------|
| `JAVA_TOOL_OPTIONS` | – | Additional JVM arguments, picked up by every JVM start (`Picked up JAVA_TOOL_OPTIONS: …`). The only way to pass JVM flags to the container image, because its entry point is fixed to `java -jar app.jar`. |
| `HOME` | `/root` | **No effect.** Java resolves `user.home` from the operating system's user database, not from `HOME`, so the state directory `~/.bucketeer` cannot be relocated this way. Use `JAVA_TOOL_OPTIONS=-Duser.home=/data` instead. |
| `LANG` / `LC_ALL` / `LANGUAGE` | – | No effect on the UI language: the browser's `Accept-Language` header decides, and the bundled translations are German / English / Spanish. |

## Container example

```bash
podman run -p 8080:8444 \
  -e TZ=Europe/Berlin \
  -e BUCKETEER_ENCRYPTION_KEY=your-secret-key \
  -v bucketeer-data:/root/.bucketeer \
  bucketeer:0.9.4
```

The state directory is `~/.bucketeer` — `/root/.bucketeer` in the image, which runs as root. Mount a volume there (as above) or relocate it with `JAVA_TOOL_OPTIONS=-Duser.home=/data` plus a volume on `/data`. The seed mode for test data is documented in [Getting Started](Getting-Started).

## Encryption key

Bucketeer encrypts S3 credentials at rest. The key is resolved in this order:

1. **Environment variable** `BUCKETEER_ENCRYPTION_KEY` – use this for production or shared deployments
2. **Key file** `~/.bucketeer/encryption.key` – auto-loaded if present
3. **Auto-generated** – on first run, a random 256-bit key is generated and saved to `~/.bucketeer/encryption.key`

The auto-generated key means zero configuration for personal use. For production, set the environment variable:

```bash
export BUCKETEER_ENCRYPTION_KEY=your-secret-key
java -jar bucketeer-0.9.4.jar
```

> **Warning:** if the key changes or is lost, existing credentials in `~/.bucketeer/servers.json` can no longer be decrypted. Re-enter server credentials via the [Configuration page](S3-Server-Configuration) in that case.

## Works, but leave it alone

The following variables control the bundled translations and the caching headers of the static CSS/JS files. They are listed for completeness only — changing them breaks the UI language or asset caching.

| Variable | Default |
|----------|---------|
| `SPRING_MESSAGES_BASENAME` | `messages` |
| `SPRING_MESSAGES_ENCODING` | `UTF-8` |
| `SPRING_MESSAGES_FALLBACK_TO_SYSTEM_LOCALE` | `false` |
| `SPRING_WEB_RESOURCES_CHAIN_STRATEGY_CONTENT_ENABLED` | `true` |
| `SPRING_WEB_RESOURCES_CHAIN_STRATEGY_CONTENT_PATHS` | `/css/**,/js/**` |
| `SPRING_APPLICATION_NAME` | `bucketeer` |

## See also

- [Getting Started](Getting-Started) – running the jar, Docker / Podman, seed mode
- [Configuration](Configuration) – the settings dialog, scan limits, parallel listing, DuckDB Quack
- [REST API](REST-API) – the optional API token
- [Development](Development) – `--seed` options and extending the app