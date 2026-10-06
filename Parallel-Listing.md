# Parallel Listing

Every operation that streams a whole prefix — searches, ZIP downloads, snapshots and the REST list endpoints — first decides **how** to list it: as one flat, paginated stream (sequential) or as one recursive listing per top-level common prefix (parallel). The decision is made per query, from a small sample, and costs at most a handful of extra `ListObjectsV2` calls on a cache miss.

## The two listing tactics

Both tactics transfer the **same payload** — the difference is only the number of S3 round trips:

- **Sequential** — a single paginated `ListObjectsV2` stream without delimiter over the whole prefix. One request per ~1000 objects. Best when objects are spread thinly across many sub-prefixes, where splitting would multiply the request count without shortening the transfer.
- **Parallel** — one recursive listing per top-level common prefix. Each worker lists its own prefix (with its own continuation token) on a dedicated thread. Useful only when the individual sub-prefixes are large enough that fewer, overlapping round trips beat one long stream.

The result pages are merged on a single thread, so the result set is **identical** regardless of the tactic; parallel listing only changes the speed.

## When splitting pays off (decision rule)

After a cheap common-prefix scan (one `ListObjectsV2` with delimiter `/`, page size 1000), the app knows the top-level prefixes of the scope. It then samples a handful of them, measures how many objects each holds, and estimates the request counts:

- sequential ≈ `⌈P·A / 1000⌉` requests (one flat stream over `P` prefixes with `A` objects each)
- parallel ≈ `P·⌈A / 1000⌉ + ⌈P / 1000⌉` requests (per-prefix streams plus the level pages, page size 1000)

**Parallel wins when the parallel request count, divided by the worker count, is smaller than the sequential request count:**

```
P·⌈A/1000⌉ + ⌈P/1000⌉   <   N · ⌈P·A/1000⌉
```

Because one sequential request still costs one full round trip, the practical threshold is roughly **`A > 1000 / N`** — a sub-prefix needs to hold about `page size / worker count` objects before splitting it off pays. Example: with 8 workers, splitting pays off only when sub-prefixes hold more than ~125 objects each. That is why a bucket with **thousands of prefixes but 1–3 objects each stays sequential** even though it is highly structured — parallelizing it would fire thousands of tiny requests and make everything slower.

A few inputs always stay sequential: fewer than 2 top-level prefixes, `parallelism < 2`, an empty sample set, or a measured median of zero. An incomplete or failed analysis can therefore never push a listing onto the more expensive path.

### Conservative measurements

- **Sampling** — the samples are drawn randomly from the *first level page only* (never from a full prefix walk) and each sample is one `ListObjectsV2` call with the normal 1000-object page cap. The default is 8 samples (configurable, 1–64); the sample runs are issued in parallel on short-lived `s3-analyze-*` threads, so a cache miss costs roughly one round trip.
- **Median** — the decision uses the *lower middle value* of the sample object counts, which errs towards the sequential listing.
- **Truncated pages** — a sampled prefix whose first page is full (1000 objects) only proves "at least 1001". The sample counts as `page + 1` (lower bound), so the estimate is deliberately conservative.
- **Cache** — the measured profile is cached per `server|bucket|prefix` for **15 minutes**, so repeated queries over the same scope pay the sampling cost once. Raising the configured sample count re-probes the scope; the sample size is not part of the cache key.

## The workers

Each parallel listing runs on a **dedicated fixed pool** of exactly `N` daemon threads (`s3-list-*`) that is torn down when the listing ends (via `shutdownNow()`). Relying on a shared, queue-bounded executor would silently under-provision: such an executor only grows beyond its core size once its queue is full, so the configured parallelism would not be honoured. A dedicated pool guarantees that `N` workers actually start, and that no worker outlives the listing.

The listing itself guards against early termination: a shared stop flag plus a `CountDownLatch` stops the harvesters as soon as `maxObjects` is reached, and the limit is re-checked after the final page drain — so even very fast workers cannot slip a late page past the limit.

## Configuration

Two server-side settings (Settings dialog → block **Query**, stored in `~/.bucketeer/settings.json`, apply to every browser):

- **Parallel listing threads** (`queryParallelism`) — worker count, `0`–`32`, default 4. `0` or `1` forces sequential listing for every scope. Values above 32 are clamped. `-1` resets to the `bucketeer.query.parallelism` yml default (see [Environment Variables](Environment-Variables)).
- **Prefix analysis samples** (`querySampleSize`) — samples drawn per scope before the tactic decision, `1`–`64`, default 8. Higher = more accurate measurement, more analysis requests on a cache miss. `-1` resets to the default. There is intentionally **no** yml property for this value.

## Failure handling

If the common-prefix scan or the prefix analysis throws, the query falls back to the plain sequential listing — the analysis is an optimization, never a correctness requirement. The fallback is logged at WARN level with the reason.

## Listing report

After a search finishes, an **info icon** appears in the results header and opens the *Listing report* for that query: server, bucket, resolved prefix, when the listing ran, the worker count, and whether it was sequential or parallel — including *why* (favourable/unfavourable analysis, a single top-level prefix, disabled parallelism, or a fallback after a failed analysis). When a prefix analysis ran, the report also shows the measured median objects per prefix, the sample count, the top-level prefixes, and whether the analysis was reused from the 15-minute cache.

The report deliberately carries no wall-clock measurements — it explains the *tactic*, not the *speed*. It also costs no extra S3 requests: it is the decision the query already made, made visible. The report lives in the session and covers the last search; snapshot views, ZIP downloads and the stateless `/api/v1` endpoints do not produce one.

## Where the code lives

- `application/BucketeerService` — the tactic decision (`fetchAllObjects`) and both listing implementations
- `application/PrefixProfile` — the measurement model and the decision rule (`prefersParallel`)
- `application/PrefixAnalyzer` / `application/S3PrefixAnalyzer` — the sampling implementation, the 15-minute cache, and the test-only clock hook
- `application/ListingReport` — the tactic report produced for every query and surfaced in the results header

See [Configuration](Configuration) for the settings dialog, and [Development](Development) for the test data seeder used to reproduce structured buckets.