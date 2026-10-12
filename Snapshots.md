# Snapshots

Snapshots save the complete result set of a query (all objects under the searched prefix) as a Parquet file with metadata. This allows comparing results over time to detect new, removed, or changed objects.

> **Important:** A snapshot always contains the **full, unfiltered** object set that was loaded (all objects under the searched prefix). The on-screen filters (name contains, size range, date range) only refine the *view* of the current results and are **never** part of a snapshot.

**Saving a snapshot:**
- Run a query, then click the **bookmark-plus** icon in the results title bar
- The snapshot is auto-named from the query parameters (e.g. `my-bucket / data/2024/*`)
- The snapshot stores all objects under the prefix (unfiltered)
- While the snapshot is being created, the save button shows a spinner so you can see that the creation is in progress

**Snapshot list (navbar bookmarks icon → `/snapshots`):**
- Dedicated page listing all saved snapshots with server, bucket, prefix, date and object count
- **Compare selected** – select exactly two snapshots with checkboxes and click **Compare selected** to show a diff (added, removed, changed objects)
- Both snapshots must have the same server, bucket and prefix to be comparable
- **Repeat snapshot** – creates a new snapshot with the same parameters (server, bucket, prefix, key) against the *current* state of the objects (see below)
- **Open in file manager** – reveals the snapshot parquet file in the OS file manager (via the snapshot row's &#8942; context menu)
- **Delete** – removes a snapshot (via the snapshot row's &#8942; context menu)

**Diff export:**
- After comparing two snapshots, the diff can be downloaded as CSV

**Snapshot CSV export:**
- Each snapshot row's &#8942; context menu offers two one-click CSV exports:
  - **Export as CSV (prefix + key)** – two columns `prefix,key` (the prefix is everything up to and including the last `/`; empty when the key has no `/`), ordered by the full key. Formatted so the file can be re-imported into [Key Check](Key-Check) — remember to tick *has header row* there
  - **Export as CSV (parquet schema)** – the full snapshot schema `key,bucket,size_bytes,last_modified,etag`
- Both files are UTF-8, comma separated, with a header row
- **Known limitation:** a prefix or key that itself contains a comma is written as a quoted field (RFC 4180). Key Check's importer splits on the delimiter without honouring quotes, so such a file cannot be re-imported — use a delimiter that does not occur in the data there

**Retention:**
- Snapshots are automatically cleaned up after a configurable number of days
- Default: 30 days, configurable in **Settings** (`/settings`)
- Retention is stored in `~/.bucketeer/settings.json`

**Search History:**
- The search history size can be configured in **Settings** (`/settings`)
- Default: 50 entries, configurable up to 500
- Set to 0 to disable history tracking
- The **Name contains** result filter keeps its own history (last 20 terms by default); its size is configured separately in **Settings** (`/settings`)

**Query Settings:**
- **Max objects per query** stops fetching after the given number of objects (`0` = unlimited)
- If the limit is reached, the status line shows an amber **"limit reached"** hint – not all objects were loaded

## Load into results

A saved snapshot can be loaded back into the results table on the main page. The data is read from the snapshot file, so **no S3 scan is needed** – the query is resolved from the stored Parquet data.

**How to use it:**
1. Open the **Snapshots** page (navbar bookmarks icon → `/snapshots`)
2. Open the snapshot row's &#8942; context menu and choose **Load into results**
3. You are redirected to the main page; the results table is filled with the snapshot's objects
4. The search section is prefilled with the snapshot's **server, bucket and prefix**, and the status line shows the snapshot's **date and time** (where the query's load time is normally shown)
5. All regular results features keep working on the snapshot data: **filtering** (name / size / date), **sorting**, pagination, the info popover, selection & batch operations, export and saving a new snapshot

**Why use it:**
- Quick point lookups and filtering on a historical result set without repeating the S3 pagination – especially useful for large buckets
- Re-inspect the stored objects at the time of the snapshot, even after things changed on the server
- The data comes from the local Parquet file and works even if the S3 server is not reachable (displaying and filtering still work; server-dependent features such as move/delete/download need the live server)
- Combined with a **new search**, the snapshot's server/bucket/prefix can be used as a starting point for a fresh, live scan

**Notes:**
- Loading a snapshot **replaces the current query results** (the in-memory result set). The snapshot's server is only shown in the header as a hint – a new search still runs against the currently selected server
- The size filter matches the size displayed in the table (rounded to two decimal places), so a filter at the exact displayed value keeps the object visible
- **Clear results** (the × icon in the results title bar) empties the loaded snapshot and resets the query session; the search form stays filled

## Repeat snapshot

A snapshot can be *replayed* against the live server to capture the current state of the same search:

**How to use it:**
1. Open the **Snapshots** page (navbar bookmarks icon → `/snapshots`)
2. Open any snapshot row's &#8942; context menu and choose **Repeat snapshot**
3. Bucketeer runs the same query (server, bucket, prefix, key) synchronously against the **current** objects on the server – a spinner indicates the running creation
4. On completion you are redirected to the snapshot list, where a **new** snapshot entry appears with the same auto-name but a fresh timestamp and object count
5. The original snapshot is left untouched, so you can select both and **Compare selected** to see what changed since the old snapshot

**Notes:**
- The repeat runs against the snapshot's stored server; the selected server in the header is switched accordingly for this operation
- Like every snapshot, a repeated snapshot contains the full unfiltered object set – on-screen view filters never apply
- If the repeated query yields no objects, no snapshot is created and an error is shown
- The name is derived from the snapshot's original parameters, so repeated snapshots of the same query share the same auto-name and are kept apart only by their creation timestamp and ID
