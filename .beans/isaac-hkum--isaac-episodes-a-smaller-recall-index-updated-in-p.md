---
# isaac-hkum
title: 'isaac-episodes: a smaller recall index, updated in place when an episode closes'
status: in-progress
type: task
priority: normal
created_at: 2026-12-10T14:49:25Z
updated_at: 2026-12-10T14:56:11Z
---

After isaac-7pe8 and isaac-37gm, recall reads only the index, but the index is still larger than it needs to be in memory, and it is rebuilt whole whenever an episode closes. Measured on 2026-12-10 for the largest crew: 4,308 vector rows (2,154 scenes) and a word index over 3,254 scenes. That's 19 MB on disk (5.7 MB `index.edn`, 13 MB `vectors.bin`) and an estimated 75 MB in memory.

## What happens today

- **Vectors widen on load.** `vectors.bin` holds 16-bit values (cosine components scaled by 10,000), but `read-index` turns each row into an `int-array`, which is 4 bytes a value. That's 26 MB in memory for 13 MB on disk.
- **Words are separate strings.** Each scene's `:tokens` is a set of separate strings: about 526,000 string entries for that crew, likely 40–50 MB of heap.
- **Every close rebuilds everything.** `lifecycle/index-after-close!` calls `index-crew!`, which:
  1. lists every closed episode and reads every scene file (`list-closed-scenes`);
  2. checks each scene's session still exists;
  3. re-tokenizes every scene;
  4. rewrites both files in full;
  5. invalidates the cache, so the next recall re-parses the whole index.

  A busy night closes many episodes, and each close pays for the entire crew.

## Wanted

1. **One-byte vectors.** Store each component as a signed byte (int8), with a scale per row or per index. Keep it as a `byte-array` in memory and score on bytes. That halves the vectors again: about 6.6 MB on disk and in memory for that crew.
   - Ranking must stay effectively the same. A spec compares top-10 hits for a fixture set of queries against the 16-bit version and allows only ties to reorder.
   - If that bar isn't met, keep 16-bit and hold the vectors as `short-array` (13 MB) instead of `int-array`.
2. **Words as ids.** One vocabulary per crew (term → int). Each scene's words become an `int-array` of term ids, and document frequency becomes an int array indexed by term id. Scoring is unchanged.
3. **Incremental update on close.** Closing an episode adds only that episode's sealed scenes:
   - embed them;
   - append their vectors to `vectors.bin`, their rows and words to the index (new terms extend the vocabulary), and update the counts;
   - update the in-memory cache in place, so no reload.

   No scan of other scenes and no full rewrite. Pruning deleted sessions and a full rewrite happen only in `isaac episodes index`, run by hand or on a schedule. A recall that meets a row whose scene is gone skips it.
4. **Append-safe files.** Appends must not leave a half-written index if the process dies mid-write. Either write a small append log merged by `episodes index`, or write new segments then swap a manifest atomically.

## Acceptance

- Specs: int8 round-trip; the ranking-parity bar above; terms stored as ids with scores unchanged against the current word index.
- A spec: closing an episode reads no scene files outside that episode (fs spy), rewrites neither full file, and the next recall uses the updated cache without re-reading the index.
- A spec: a process killed mid-append leaves an index that still reads (the previous state or the new one).
- `isaac episodes index` still rebuilds and prunes in full.
- `bb ci` passes. Report in-memory size for a fixture index before and after, measured as the heap delta around a cold load.

## Ungated

A performance and storage change with unchanged results (within the stated parity): the specs are the contract, and verification is by reviewer.

## Work checkpoint (2026-12-10)

Done: branch `isaac-episodes/bean/isaac-hkum` pushed at `a512b6d`. Short-array vectors, integer vocabulary/DF, per-episode atomic segments, incremental cache, missing-scene skip, full rebuild/prune; focused `bb spec --focus spec/isaac/session/episodes/recall/query_spec.clj` green (256 examples); previous `bb ci` green (before final missing-scene change).
Next: run `bb ci`, add a cold-load heap delta fixture measurement and verify the int8 fallback contract; review segment publication/crash and scene existence rules; close with `bb bean-gate verify isaac-hkum` (ungated, exit 2 expected). Resume at `src/isaac/session/episodes/recall/query.clj:155` and `spec/isaac/session/episodes/recall/index_spec.clj:190`.
