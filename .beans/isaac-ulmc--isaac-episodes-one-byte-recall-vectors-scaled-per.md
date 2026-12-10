---
# isaac-ulmc
title: 'isaac-episodes: one-byte recall vectors, scaled per vector'
status: in-progress
type: task
priority: normal
created_at: 2026-12-10T16:58:30Z
updated_at: 2026-12-10T16:59:03Z
---

Store recall vectors as one byte per value, with a scale per vector. isaac-hkum kept 16-bit vectors (`short[]` in memory) as its fallback, without measuring 8-bit ranking.

## Measured (2026-12-10)

The largest crew's index: 4,312 vectors × 1,536 dims, `text-embedding-3-small`, stored scaled by 10,000. The largest stored value is 1,828, so 16 bits carry only about 12 bits of real precision.

300 random gist vectors were used as queries against all rows, comparing cosine top-10 between the current 16-bit values and int8:

| int8 variant | Same top-1 | Top-10 overlap | 16-bit top-5 kept in int8 top-10 | Largest cosine error |
|---|---|---|---|---|
| One scale per index | 99.3% | 9.91 / 10 | 5.00 / 5 | 0.0028 |
| **A scale per vector** | 99.3% | 9.94 / 10 | 5.00 / 5 | 0.0021 |

The two top-1 changes were near-ties. That was the vector channel alone; the blended score (lexical + recency) dampens it further.

## Wanted

- **Per-vector int8.** Each vector is stored as `byte`s plus one scale for that vector (its max absolute value, so the values span ±127).
  - Cosine is computed from the bytes and each vector's norm, held as precomputed floats alongside.
  - In memory: a `byte-array` per row, or one packed `byte-array` for the whole index, plus a `float-array` of norms or scales. No widening to `short` or `int`.
- **File format.** `vectors.bin` becomes int8 (format `:int8-scaled`, recorded in `index.edn`, with the per-row scales stored once).
  - Old `:short-le` indexes, isaac-hkum segments and legacy `vectors.json` all convert on first load and on the next `episodes index`, with no re-embedding.
  - Episode-close segments append int8 too.
- **Query side.** The query vector stays full precision. Scoring a float query against byte rows is fine.
- **Expected sizes for that crew:** vectors 13.3 → about 6.7 MB on disk and in memory; total heap for the index about 20 → 13 MB.

## Acceptance

- **The parity bar as a spec,** on a fixture of at least 1,000 random unit vectors at 1,536 dims, with 100 queries, 16-bit against int8:
  - same top-1 for at least 98% of queries;
  - top-10 overlap averaging at least 9.8;
  - every 16-bit top-5 inside the int8 top-10;
  - largest cosine error under 0.005.
- Round-trip specs for the int8 format, plus conversion from `:short-le`, from hkum segments and from `vectors.json`, with recall results within the bar.
- Episode close appends int8 rows, and the warm cache extends in place, as in isaac-hkum.
- A heap measurement for the fixture before and after (cold load, GC around it), reported in the bean.
- Runs under Babashka (typed NIO buffers) and the JVM.
- `bb ci` passes.

## Ungated

A storage change within the stated parity bar: the specs are the contract, and verification is by reviewer.
