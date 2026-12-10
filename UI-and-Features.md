# UI & Features

## Dark Mode

Click the moon/sun icon in the navigation bar to toggle between light and dark mode.
The preference is saved in the browser and persists across sessions.

## Bucket Dropdown

The bucket selector is a dropdown populated from the configured S3 server.
Select a server first, then choose a bucket from the list.

<!-- Screenshot: docs/screenshots/bucket-dropdown.png -->

## Scan Bucket (Prefix Explorer)

The folder icon (&#128193;) to the right of the bucket dropdown opens a scan dialog for the selected bucket.
It lets you explore the **common prefixes** of the bucket level by level — no search prefix required.

- **Drill-down**: click any entry to descend into it. Each entry is a folder whose name is relative to the current path; clicking the folder icon next to the prefix field adopts that prefix as your search prefix.
- **Breadcrumb**: the current location is shown as a clickable path; every segment is preceded by the number of contained sub-prefixes in parentheses (e.g. `testdata (1) › events (16) › shard-00 (1)`, capped at `1000+`).
- **Pagination**: only one page is fetched per request (`max prefixes per scan`). Use **Load more** to fetch the next page; at the end of a scan level clicking an entry or the level up button starts a fresh scan.
- **Filter**: the filter field below the current prefix filters the already loaded entries client-side (case-insensitive substring). While a filter is active, *Load more* is hidden; clearing the filter restores the full loaded list.
- **Current prefix**: read-only row showing the path of the currently listed level, with a copy button to adopt it into the search field.
- **Limits**: only prefixes are listed — objects appear directly under a level are not shown. The scan stops at the configured **max scan depth** with a clear error message; leaf levels show "No prefixes found".

The per-browser **max prefixes per scan** (i.e. page size) and **max scan depth** are configurable on the Settings page; the server enforces hard caps from `application.yml` when present (see [Configuration](Configuration)).

## Upload

The upload button (&#8595; arrow) in the navigation bar opens a dialog to upload local files
to any configured server and bucket. Choose server, bucket and an optional prefix
(suggestions from your favorites and search history), then pick one or more files.
Uploads to a server marked as [read-only](S3-Server-Configuration#read-only-servers) are refused with a message.

<!-- Screenshot: docs/screenshots/upload.png -->

## Favorites & History

**Favorites** save a named combination of **server + bucket + prefix template + key** for quick reuse.
They are stored in the browser's `localStorage` — no server-side state required.

**Search history** is maintained automatically. Every submitted search combination is saved and the most recent entries are shown in the combobox.

The combobox input at the top of the page searches both favorites and history as you type:
- Favorites are shown with a ★ icon and can be deleted via the × button in the dropdown
- History entries are shown with a ↻ icon and appear in order of last use
- Use the **trash icon** next to the input to clear the search history
- Click the **bookmark icon** in the search panel header to save the current search as a favorite

## Results Panel

- Click the maximize icon to expand the results panel to full width
- A resolved prefix popover shows the computed S3 path on hover

**Status line:** once the query finishes, the status line shows
- how many objects were loaded (`1250 objects loaded.`)
- how long the query took and at what wall-clock time it finished, e.g. `[14:32:05] · 12.4s`
- an amber `limit reached` hint when the configured **max objects** limit stopped the query early

**Aborting a query:** the search button (magnifier) doubles as the cancel button — while a search is running it turns into a cancel (✕) icon. Clicking it again stops the listing at the next page boundary (in parallel mode the worker threads are shut down), flips the query to *cancelled* and shows `1250 objects loaded. – Query cancelled` in amber. The partial results are discarded — the results table stays empty and the next search starts fresh. Very small queries may finish before the toggle is noticed; the search then completes normally and the icon reverts to the magnifier.

**Clear results (× icon):** the button on the right side of the results title bar empties the results table and resets the query session (search form, favorites and history stay untouched). Use it to start fresh without navigating away — a re-render of the page keeps the results cleared.

When a **snapshot is loaded into the results** (see [Snapshots](Snapshots)), the status line shows the snapshot's save date and time instead of a load duration.

<!-- Screenshot: docs/screenshots/results.png -->

## Sorting

Click any column header (**Name**, **Size**, **Last Modified**) to sort the results.
Click the same header again to reverse the sort direction.

- The active sort column is indicated by an up/down arrow
- Sort state is preserved when navigating away and back (e.g. to Settings or Help)
- A new search resets sorting to the default (Name, ascending)

## Selection

The selection lets you collect objects across multiple searches as **batches** and download them all at once as a ZIP file.

**Adding items:**
- Select individual rows with the checkboxes and click the **cart-plus** icon
- Or click the **cart-check** icon to add all currently filtered results as a single batch

**Selection page (`/cart`):**
- Each batch shows its server, bucket, prefix, applied filters, object count and total size
- Tick batch checkboxes and use **Move selected**, **Delete selected** or **Download as ZIP** — all actions operate on the **selected** batches only
- Move / delete / download are blocked when the selection spans **multiple servers or buckets**
- **Clear selection** removes all batches

**ZIP layout:** the download is named `bucketeer-cart-<yyyyMMdd_HHmmss>.zip` and stores every object as `<zip name>/<bucket>/<full key>`, so unpacking yields one folder named like the ZIP file, with bucket and prefixes kept as folders below it. All selected batches form **one set**: an object contained in several batches is written only once. Directory keys (ending in `/`) are skipped, and `.`/`..` segments are dropped from key paths. To get batches as separate sets, download them one at a time.

The selection persists across searches and page navigations within the same session.
Duplicate batches (same server, bucket, and key set) are not added twice.

## Move & Delete Objects

Open the row context menu (right-click a result row or use the &#8942; button) to access per-object actions:
- **Move** – opens a dialog to enter the target key in the same bucket. Move is implemented as S3 **copy + delete**: the source is only deleted after a successful copy. If an object already exists at the target, the move is **skipped and reported** instead of overwritten.
- **Delete** – permanently deletes the object after a confirmation dialog.

Both actions also work as **batch operations** on the selection page (`/cart`). Batch moves replace the **object's own folder** (everything up to the last `/`) with the target prefix: `data/shard-00/test1/file.odt` moved to `archive/` becomes `archive/file.odt`. Objects keep only their file name — files collected from subfolders are moved **flat** into the target prefix. You only enter the target prefix; the source folder is taken from each object's key.

> **Skip semantics:** Objects whose target key already exists are **not overwritten** — they are skipped and recorded as `SKIPPED` in the **Action History**. When you move many objects at once (e.g. hundreds), it is **your responsibility** to ensure target keys are unique; otherwise objects are skipped. Check the Action History (`/history`) to see exactly what was moved, skipped or failed.

Every action (successful, skipped or failed) is recorded in the **Action History**.

On a server marked as [read-only](S3-Server-Configuration#read-only-servers), move and delete — single and batch — are refused: the dialog shows a message and the action is cancelled.

## Object Tags

Every result row has a **&#8942; button** that opens the row context menu; right-clicking the row does the same. The menu offers download, copy download link, show tags, move and delete. The read-only **tags dialog** shows the S3 tags of the object, fetched live from the server (key/value pairs); an object without tags shows "no tags" instead of an error. Seeded test data is tagged with `type=testdata` and `loader=seedrunner`. The same context menu pattern is used consistently on the **Key Check** and **Snapshots** pages for their per-row actions.

## Action History (`/history`)

Every move, delete and upload is logged as an audit entry in `~/.bucketeer/actions/actions.jsonl` with timestamp, action (move/delete/upload), origin (results/selection), server, bucket, source key, status (moved/skipped/deleted/uploaded/failed), and for failed operations the error message. On the Action History page you can review the log, clear it, or download it as JSON. Undoing a move is refused when the entry's server is marked as [read-only](S3-Server-Configuration#read-only-servers).
