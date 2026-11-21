# Screenshots

A quick visual tour of Bucketeer, using local MinIO test servers.

### Main Page

![Main Page](images/screenshots/main-light.png)

Search results for the prefix `testdata/events/` in bucket `bucketeer-test` with 2993 objects: paginated, sortable and filterable by name, size and date.

---

### Main Page (Dark Mode)

![Main Page (Dark Mode)](images/screenshots/main-dark.png)

The same view in dark mode. Use the moon/sun icon in the navigation bar to switch.

---

### Selection

![Selection](images/screenshots/selection.png)

Whole queries collected from different servers and buckets, with object count and total size, ready to download as a ZIP.

---

### Key Check

![Key Check](images/screenshots/key-check.png)

Keys from a CSV file (prefix + key per line) checked against a bucket, with filterable results: existing, missing and errors.

---

### Snapshots

![Snapshots](images/screenshots/snapshots.png)

Saved query results across servers. Two snapshots of the same prefix are compared here: 3 objects were removed in between.

---

### Text Tools

![Text Tools](images/screenshots/text-tools.png)

Base64 and URL encoding, timestamp conversion, JSON formatting and SHA-256, shown here encoding a string to Base64.

---

### Settings

![Settings](images/screenshots/settings.png)

All settings in one dialog: query options such as page size and parallel listing threads, plus prefix variables with a live preview.

---

### S3 Servers

![S3 Servers](images/screenshots/s3-servers.png)

The configured S3 servers with endpoint, region and certificate check. Reorder them by drag and drop; credentials are stored encrypted.

---
