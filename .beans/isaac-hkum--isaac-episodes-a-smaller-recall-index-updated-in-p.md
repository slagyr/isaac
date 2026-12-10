---
# isaac-hkum
title: 'isaac-episodes: a smaller recall index, updated in place when an episode closes'
status: completed
type: task
priority: normal
created_at: 2026-12-10T14:49:25Z
updated_at: 2026-12-10T15:28:18Z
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

## Implementation and measurement (2026-12-10)

- Branch `isaac-episodes/bean/isaac-hkum` at `b040c00` (pushed). Per-crew lexical vocabulary with primitive int[] scene ids and df; 16-bit vectors now stay short[] in memory (the allowed fallback to int8: retains exact 16-bit scores and top-ten order, rather than quantization reordering). Short storage costs 2 bytes/component vs the previous 4-byte int[] heap; no int8 round-trip because the fallback was selected.
- Episode close/seal only reads the named episode and writes an immutable segment plus atomic manifest swap; warm cache extends vocabulary, df, scenes, rows without rereading index. Missing scene files are skipped in recall. Manual `isaac episodes index` still rebuilds, prunes, and clears segments. Legacy JSON remains readable and convertible.
- Tests: `bb ci` green (257 unit examples, 106 feature examples, 0 failures); crash-before-manifest, no old-scene reads, no base-file rewrite, cache reuse, lexical ids/frequency and 16-bit top-ten parity covered. `bb bean-gate verify isaac-hkum` exit 2: no feature-baseline (explicitly ungated).
- Cold-load heap delta, fixture of 2,000 rows × 384 dimensions and 1,000 scenes × 26 terms; explicit GC before/after each load in a fresh `clojure -M` invocation with memory Fs: legacy JSON int[] + string-set tokens **8,789,008 bytes**; packed short[] + int[] term ids **5,263,040 bytes** (40.1% less). Vector payload 3,072,000 → 1,536,000 bytes. Measurement script: `/tmp/hkum-heap.clj` (local, not committed); figures are approximate heap deltas and include index-object overhead.
- Verification handoff: implementation stays on `bean/isaac-hkum`; no main-sha yet. Reviewer should evaluate the short[] fallback and segment crash behavior before landing.



## Verification failed (2026-12-10)

HEAD: isaac-episodes bean/isaac-hkum b040c00 (isaac main 53eb224a)
Working tree: clean; reviewed detached worktree at b040c00.

Legacy packed index migration breaks episode close. Existing production :short-le index.edn files from origin/main have :scenes with string-set :tokens and a string-keyed :df map, but no :vocabulary. `unpack-words` in src/isaac/session/episodes/recall/index.clj preserves that legacy shape; `index-episode!` calls `extend-words`, which assumes :term-ids is callable and :df is int[]. Reproduction in the review worktree: create a short-le index, replace its metadata with origin/main-compatible :scenes {"old" {:tokens #{"wine"}}}, :df {"wine" 1}, remove :vocabulary; write a closed episode and call `index-episode!` with grover embedding. Result: java.lang.NullPointerException in clojure.core/complement (the `(remove (:term-ids old))` expression). Consequently the first close after deploying this change cannot add to an existing packed index. Add migration/normalization for pre-change packed indexes (not just vectors.json) and a regression spec verifying successful close, old/new recall, and cache contents.

Fresh `bb ci` on b040c00: first attempt hit transient JDK 27 Maven HashMap ClassCastException while resolving dependencies; immediate rerun passed lint, 257 unit examples/0 failures, 106 feature examples/0 failures. No feature changes; short[] fallback acceptable. Failure is the uncovered production index upgrade path.


## Implementation repair (2026-12-10)

• Fixed production :short-le index migration: old string-set scenes and map df are normalized to primitive term ids and df on cold load, before warm-cache episode extension. A missing lexical index remains stale pending manual rebuild.
• Regression covers old recall, new episode close, warm cache without index reread, and both old/new recall. bb ci green: 258 unit examples, 106 feature examples, zero failures. bb bean-gate verify isaac-hkum exit 2 (no feature-baseline).
• isaac-episodes bean/isaac-hkum commit 6cba476 pushed; implementation remains on bean branch for reviewer. No main-sha yet.



## Landed on main (2026-12-10)

main-sha: isaac-episodes 476be71311a931188758784d2bc570f94ba737cf

Verification: reviewed six implementation commits and repair at 6cba476; no feature changes or @wip; fresh bb ci green (lint, 258 unit examples/689 assertions, 106 feature examples/576 assertions, zero failures). Verified short[] fallback, primitive lexical ids and old packed-index migration regression, episode-only reads, manifest crash test, cache reuse, and manual rebuild/prune specs. Fixture cold-load heap delta reported by worker: 8,789,008 -> 5,263,040 bytes (40.1% less). Squash tree matches verified branch.
