# Bucketeer

A web-based **S3 object browser** for any S3-compatible server — list, filter, sort, download, move, delete and compare objects in your browser.

> **Latest version: 1.1.0 — 2026-11-20**

## Features

- Browse & search paginated results, client-side filtering by name, size and last-modified date, sortable columns; sizes shown and filtered in KB, MB or GB (display setting)
- Fast search: searches, ZIP downloads, snapshots and the REST list endpoint pick the listing strategy per query — a quick prefix analysis decides between a sequential flat stream (many tiny sub-prefixes) and a parallel per-prefix harvest (large sub-prefixes); same result set, much faster; worker count via `bucketeer.query.parallelism` (see [Parallel Listing](Parallel-Listing))
- Listing report: after each search an info icon next to the result status opens a report with server, bucket, resolved prefix, search time, worker count and which listing strategy ran (sequential or parallel) — including the reason and, when an analysis ran, the measured median objects per prefix and whether it was reused from the cache
- Abort query: the search button doubles as a cancel toggle — while a search is running it turns into a cancel icon; clicking it again stops the listing at the next page boundary (worker threads are shut down in parallel mode), the partial results are discarded and the status line shows how many objects were already loaded
- Settings dialog: all configuration (Query, History, Snapshots, Display, Upload, Scan) grouped into blocks, opened from the gear icon on any page
- Prefix templates that build S3 prefixes dynamically with functions and date placeholders
- Prefix variables: define reusable named templates (`@{name}`) in the settings dialog and reference them in the search prefix — resolved before the query, reusable across buckets, validated live in an editor with a test bucket / prefix / key preview
- Bucket prefix scan: explore the common prefixes of any bucket level by level, with a clickable breadcrumb (sub-prefix counts), load-more pagination, client-side filter, and adoption of any prefix into the search field — also available in the Upload and Move dialogs to pick the target prefix
- Favorites & history for quick reuse of common searches
- Searchable bucket list: the bucket selector on the main page is a combobox — typing filters the buckets by name (substring match), the matching buckets are listed live, arrow keys + Enter (or a click) select one, Escape restores the current selection and the entry `--` clears the bucket; if a bucket name is too long for the field, hovering over it shows the full name as a tooltip
- Object preview: open an object in a preview dialog with text search and maximize / restore
- Server order: arrange the configured S3 servers by drag and drop on the server configuration page — the server dropdown follows this order; the selected server is remembered across session timeouts and restarts
- Selection & bulk download as ZIP — objects are fetched in parallel (8–32 workers from `bucketeer.query.parallelism`), so large selections of small objects download many times faster
- Move & delete objects (single and batch)
- File upload (single or multiple files) into any configured bucket
- Object tags via the row context menu
- Action history for every move/delete/upload — moves can be undone (the object goes back to its original key, nothing is overwritten), and moved / uploaded objects can be shown with a query for exactly that key
- Snapshots of query results, compared over time (added / removed / changed); saved results can be loaded back into the results table for filtering without a new S3 scan; a snapshot can be exported as CSV (prefix + key, or full data); automatic cleanup of expired and orphaned snapshot files
- DuckDB-Quack: let a second DuckDB process (e.g. the CLI) query the in-memory cache of the last search over localhost — optional, enabled in the Settings dialog, token-based, connection URI and token in the server log; an `objects_enriched` view adds a local-time timestamp and the parts year / month / day / hour / minute / second for grouping by day or hour
- Key Check: verify keys from a CSV against S3 — runs in the background with a progress display and a cancel button, with paged, filterable results (existing / missing / errors)
- Text Tools: Base64 / URL encoders, timestamp conversion, JSON, SHA-256, with in-place find & replace (incl. regular expressions) and input/output areas that can be enlarged to the full dialog
- Zero-config security — S3 credentials encrypted at rest
- Built on Spring Boot 4 (Java 21); UI in German / English / Spanish; dark mode

## Documentation

- [Screenshots](Screenshots) — a visual tour of the main views
- [Getting Started](Getting-Started) — run the app (jar, Docker/Podman), custom port, test data, encryption key
- [Environment Variables](Environment-Variables) — every variable that can be set for the jar and the container image, with defaults and precedence
- [Configuration](Configuration) — application settings
- [S3 Server Configuration](S3-Server-Configuration) — add, edit and test S3 servers
- [UI & Features](UI-and-Features) — dark mode, upload, favorites & history, results, sorting, selection, move & delete, object tags, action history, bucket scan
- [Prefix Templates](Prefix-Templates) — syntax, references, functions, wildcard and chaining
- [Prefix Template Examples](Prefix-Template-Examples) — 12 worked examples
- [Query & Filtering](Query-and-Filtering) — how searches and filters work
- [Snapshots](Snapshots) — save query results, compare over time, load a snapshot back into the results
- [REST API](REST-API) — read-only terminal/scripting API under `/api/v1/` with an optional bearer token
- [Key Check](Key-Check) — verify keys from a CSV against S3
- [Text Tools](Text-Tools) — encoding, timestamp and hashing utilities
- [Development](Development) — brief notes on extending the app
