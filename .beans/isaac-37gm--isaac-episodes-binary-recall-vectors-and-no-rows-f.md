---
# isaac-37gm
title: 'isaac-episodes: binary recall vectors, and no rows for deleted sessions'
status: in-progress
type: task
priority: normal
tags:
    - unverified
created_at: 2026-12-10T04:57:27Z
updated_at: 2026-12-10T05:18:15Z
blocked_by:
    - isaac-7pe8
---

A crew's recall index stores its vectors as JSON text and keeps rows for sessions that no longer exist. On 2026-12-10 the largest crew's index was 1.3 MB of `index.edn` plus 58.6 MB of `vectors.json` (9,180 rows × 1,536 dims, ints scaled by 10,000). Of its 4,593 scenes, 1,485 belong to sessions that have since been deleted, mostly lab and sub-agent sessions.

## Wanted

1. **Binary vectors.** Write the vectors as a little-endian binary file of 16-bit ints, row-major in index-row order, beside `index.edn` (`vectors.bin`). Values in this file are already scaled ints within ±10,000, so `short` loses nothing: same scores as today.
   - `index.edn` records the format, dims and row count.
   - Read and write with typed NIO buffers (`ByteBuffer` / `ShortBuffer` bulk get and put). Babashka allows these since v1.13.221 (babashka #2041), so the bb CLI and the JVM server share one code path.
   - Stop writing `vectors.json`. Read an existing `vectors.json` once and rewrite the index as binary on the next `episodes index`, or on first read with a logged notice.
   - Expected size for that crew: about 28 MB, against 58.6 MB, with no JSON to parse.
2. **Prune rows for missing sessions.** When the index is built or updated, drop rows whose session no longer exists in the session store, or whose scene file is gone. Log how many rows were dropped.
   - `isaac episodes index` reports the count.
   - A crew's index never grows from rows that can't be recalled.

The in-memory cache from isaac-7pe8 stays keyed to the index files, so a rewritten `vectors.bin` is picked up.

## Acceptance

- A spec: write then read round-trips the rows and vectors exactly (short values, row order, dims).
- A spec: ranking for a fixture query is identical whether the vectors came from the old `vectors.json` or the new `vectors.bin`.
- A spec: an index built from `vectors.json` converts to binary and stops writing JSON.
- A spec: rows whose session or scene file is missing are dropped on the next index, with the count reported.
- The binary read path runs under Babashka (the bb CLI specs pass) and under the JVM.
- `bb ci` passes.

## Ungated

A storage-format change with identical recall results: the specs are the contract, and verification is by reviewer.

## Order

Blocked by isaac-7pe8, which rewrites the same read path in `recall/index.clj` and adds the cache. Dispatch after it lands.


## Implementation (2026-12-10)

Binary little-endian short vectors, typed NIO bulk buffers, legacy JSON migration on next index, cache invalidation, missing-session/scene pruning, and CLI dropped-row reporting. Branch `isaac-episodes:bean/isaac-37gm` at `6b99b5b`; foundation pin updated to `edc1848` for raw byte filesystem APIs. `bb ci` green (244 specs, 106 feature examples); Babashka CLI binary round-trip green. Gate exit 2 (ungated); reviewer to verify and land.
