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

**Results:**
- Table shows the full object key with status (exists / missing), size, last modified, and ETag
- Summary badges: count of existing and missing keys
- Malformed lines (single column or empty key) are shown as an error row
- Existing rows have a **&#8942; button** (right-click works too) opening the same row context menu as the results page: download, copy download link, show tags, move and delete; after a delete or move the check is automatically re-run for the affected key
- Export results as CSV with the same delimiter and header format as the input

**Export format** — the export includes the original prefix column, so the file can be re-imported:

```
prefix,key,exists,size_bytes,last_modified,etag
data/2024/,file1.parquet,true,12345,2026-07-22T10:00:00Z,abc123
data/{date(yyyy/MM)}/,file2.parquet,false,,,
```