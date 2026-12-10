---
# isaac-37gm
title: 'isaac-episodes: binary recall vectors, and no rows for deleted sessions'
status: completed
type: task
priority: normal
created_at: 2026-12-10T04:57:27Z
updated_at: 2026-12-10T05:37:56Z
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



## Verification failed (2026-12-09)

HEAD: isaac-episodes 6b99b5b (origin/bean/isaac-37gm); isaac beans 51c5a08f.
Working tree: clean in both repositories and detached review worktree.

Acceptance failure: missing scene files are not reliably pruned. `store/list-scenes` maps declared `:scene-ids` through `read-scene`, yielding nil when the file is gone. `list-closed-scenes` retains this nil scene; `valid?` omits its old scene-id, so the old rows drop, but `indexable` then embeds two payloads for the nil scene and writes two new rows with `:scene-id nil`. Reproduce in the bean branch with a nested closed episode whose `:scene-ids ["s1"]` and valid session.edn, index once, remove the scene markdown, then `index-crew!` again with a stub embedder: result is `{:new 2 :dropped 2}` and read-index still contains two rows with nil scene-id. The new pruning spec at `spec/isaac/session/episodes/recall/index_spec.clj` deletes a scene file but only asserts that `s1` remains; it does not assert absence of nil rows. Filter missing scenes before forming `pairs` and add an assertion that no new rows are embedded after the removal.

Checks: `bb ci` green (245 specs, 106 feature examples); Babashka 1.13.229 binary round trip green; sibling pins reachable from origin/main. These do not override the failing acceptance case.



## Repair submitted (2026-12-10)

Fixed missing-scene re-embedding on isaac-episodes bean/isaac-37gm at 1d1af2e. A declared scene with a deleted file now cannot form a pair; added focused regression proving two rows drop, zero new rows, an empty index, and no embed call beyond the capability probe. Red before fix, green after. bb ci: 246 specs, 106 feature examples passing. bb bean-gate verify isaac-37gm exits 2 (no feature-baseline). Await reviewer verification and landing.



## Verification failed (2026-12-09)

HEAD: isaac-episodes 1d1af2e60363c60fe37ac0930653535327ac784c (origin/bean/isaac-37gm); isaac beans c2315f6f0195d6346dde1ab4e7c62f3cb134592e.
Working tree: clean in both repositories and detached verification worktree.

Acceptance failure: migrated legacy episodes remain indexed after their backing session is deleted. In src/isaac/session/episodes/recall/index.clj, list-closed-scenes sets :backing-session only from :session-id or :thread; migration writes episodes with :migrated-from but neither of these (src/isaac/session/episodes/migrate.clj). The (nil? backing-session) branch then admits the orphan. Reproduced with fs/mem-fs: create a closed legacy episode with :migrated-from "deleted-session" and a scene, create sessions/cordelia/deleted-session/session.edn, run index-crew! with stub embeddings, delete that session.edn, run index-crew! again: first {:new 2, :dropped 0}; after deletion {:new 0, :dropped 0}, with both stale rows still present in read-index. The previous missing-scene regression is fixed, but this violates "no rows for deleted sessions". Track :migrated-from as the backing session and cover this case with a deletion/pruning spec.

Checks: bb ci green (246 specs, 106 feature examples); JVM clojure -M:spec -D spec/isaac/session/episodes/recall/index_spec.clj green (246 examples); foundation and agent pins reachable from origin/main; no feature-file changes. The green suites do not cover this migration case.


## Repair submitted (2026-12-10)

Migrated episodes now use :migrated-from as their backing session in recall pruning. Regression recreates the deleted-session case and asserts two rows dropped, zero newly embedded, and an empty index. Red before fix (expected 2 dropped, got 0); green after. isaac-episodes bean/isaac-37gm b406390; JVM focused spec 19 examples, bb ci 247 specs and 106 feature examples green. bb bean-gate verify isaac-37gm exits 2 (no feature-baseline); awaiting reviewer verification.



## Landed on main (2026-12-10)

main-sha: isaac-episodes 0281dfe865a18df3362affa62154625ce5d00730

Verification: bb ci green (247 specs, 106 feature examples); JVM focused suite green (247 examples); Babashka 1.13.229 binary round-trip green. Confirmed migrated-session and missing-scene pruning regressions, unchanged feature files, and sibling pins reachable from origin/main.
