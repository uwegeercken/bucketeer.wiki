# Key Check

The Key Check page (`/keycheck`) verifies whether keys from a CSV file exist in S3.

**Usage:**
- Select a server (navbar) and bucket
- Upload a CSV file with one key per line
- Choose the delimiter (comma, semicolon, pipe, tab)
- Indicate whether the CSV has a header row
- Click **Check** to run HEAD requests against S3

**Results:**
- Table shows each key with status (exists / missing), size, last modified, and ETag
- Summary badges: count of existing and missing keys
- Existing rows have a **&#8942; button** (right-click works too) opening the same row context menu as the results page: download, copy download link, show tags, move and delete; after a delete or move the check is automatically re-run for the affected key
- Export results as CSV with the same delimiter and header format as the input

**Export format:**
```
key,exists,size_bytes,last_modified,etag
data/file1.parquet,true,12345,2026-07-22T10:00:00Z,"abc123"
data/file2.parquet,false,,,
```
