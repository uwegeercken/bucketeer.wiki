# Key Check

The Key Check page (`/keycheck`) verifies whether uploaded object keys exist in S3.

**Usage:**
- Select a server (navbar) and bucket
- Upload a CSV/text file — **two columns per line**: `<prefix>, <key>`
- The **prefix** column may be
  - empty (the key is checked as-is), or
  - a literal path (e.g. `data/2024/`), or
  - a prefix template (e.g. `data/{date(yyyy/MM)}/` or `{left(key, 2)}/`) — see [Prefix Templates](Prefix-Templates)
- The prefix is resolved with the same template engine as the search field (the row's key and the selected bucket are available as template references) and **appended to the key** to form the full object key. The prefix may be written with or without a trailing slash — a missing slash is added automatically
- Choose the delimiter (comma, semicolon, pipe, tab) — pick one that does **not** appear inside your prefix templates (e.g. `{date(yyyy, -1d)}` contains a comma)
- Indicate whether the CSV has a header row
- Click **Check** to run HEAD requests against the combined full keys

**Running & progress:**
- The check runs in the **background**: the browser starts it and then polls for progress, so the page stays responsive even for very large files (hundreds of thousands of keys)
- A progress line shows `Processed X of Y (Z%)` while it runs
- **Cancel** stops a running check; the keys checked so far are kept and shown as results

**Results:**
- Table shows the full object key with status (exists / missing), size, last modified, and ETag
- Results are **paged** (the same page size as the results page, stored in the browser settings); only one page is rendered at a time, so a large result set never freezes the UI
- **Filters** narrow the table to `All`, `Existing`, `Missing`, or `Errors`
- Summary badges: count of existing, missing, and errored keys
- Malformed lines (single column or empty key) are shown as an error row
- Existing rows have a **&#8942; button** (right-click works too) opening the same row context menu as the results page: download, copy download link, show tags, move and delete; after a delete or move the check is automatically re-run for the affected key
- Export results as CSV with the same delimiter and header format as the input

**Export format** — the export includes the original prefix column, so the file can be re-imported:

```
prefix,key,exists,size_bytes,last_modified,etag
data/2024/,file1.parquet,true,12345,2026-07-22T10:00:00Z,abc123
data/{date(yyyy/MM)}/,file2.parquet,false,,,
```

**Known limitation — commas and quotes:**
- The importer splits each line on the chosen delimiter and does **not** interpret CSV quoting. A prefix or key that itself contains a comma is written as a quoted field (`"a,b"`) and cannot be read back.
- This is rare (templates and ordinary S3 keys have no commas). If your keys do contain the delimiter, choose a different one (semicolon, pipe or tab).
- The same applies to the `prefix,key` CSV export on the [Snapshots](Snapshots) page.
