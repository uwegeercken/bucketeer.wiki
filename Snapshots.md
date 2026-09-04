# Snapshots

Snapshots save the complete result set of a query (all objects under the searched prefix) as a Parquet file with metadata. This allows comparing results over time to detect new, removed, or changed objects.

**Saving a snapshot:**
- Run a query, then click the **bookmark-plus** icon in the results title bar
- The snapshot is auto-named from the query parameters (e.g. `my-bucket / data/2024/*`)
- The snapshot stores all objects under the prefix (unfiltered)

**Snapshot list (navbar bookmarks icon → `/snapshots`):**
- Dedicated page listing all saved snapshots with server, bucket, prefix, date and object count
- **Compare selected** – select exactly two snapshots with checkboxes and click **Compare selected** to show a diff (added, removed, changed objects)
- Both snapshots must have the same server, bucket and prefix to be comparable
- **Open in file manager** – reveals the snapshot parquet file in the OS file manager (via the snapshot row's &#8942; context menu)
- **Delete** – removes a snapshot (via the snapshot row's &#8942; context menu)

**Diff export:**
- After comparing two snapshots, the diff can be downloaded as CSV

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

---

> **Planned:** *Snapshot query* — query a saved snapshot (as an offline search layer) instead of the live bucket/prefix, for fast point lookups without repeated S3 scans.
