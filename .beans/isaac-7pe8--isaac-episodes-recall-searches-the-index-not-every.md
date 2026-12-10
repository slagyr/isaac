---
# isaac-7pe8
title: 'isaac-episodes: recall searches the index, not every scene file'
status: in-progress
type: bug
priority: normal
tags:
    - unverified
created_at: 2026-12-10T04:37:19Z
updated_at: 2026-12-10T04:53:40Z
---

Every recall search reads every scene file the crew has. Recall runs whenever a session opens or chains, so a burst of new sessions, such as an orchestrator spawning sub-agents, multiplies that work. On 2026-12-10, 16 concurrent openings drove the server past 600% CPU. The largest crew had 5,893 scenes, about 10,000 files under `episodes/`.

## What the index holds today

`recall/index.clj` packs only the embedding rows: `{:scene-id :kind :model}` plus a vector per row, in `recall/<crew>` meta EDN and a vectors JSON file. `recall/query.clj` then:

1. Reads and parses the whole index (EDN + JSON) on every call. Nothing is cached.
2. Calls `scene-lookup`, which runs `store/list-episodes`, then `store/list-scenes`, then `read-scene` for every scene. Each read also lists directories (`nested-episode-refs`). This is only to get `:gist`, `:text` and `:ended-at`.
3. Tokenizes every scene's gist and text (`score/token-set`) for the lexical score and document frequency.

So the vector half of the search is indexed, but the lexical and recency half goes back to every file every time.

## Wanted

- The index carries what scoring needs:
  - each scene's `:episode-id`, `:ended-at` and `:gist` (for the hit's gist text);
  - its token set or term counts;
  - the collection's document-frequency table.
- Build it when `episodes index` runs, and update it when a scene is sealed.
- `query` reads no scene files: index only.
- Parsed index cached in memory per crew and reused until the index files change (by mtime and size, or a generation number written with the index).
- Results unchanged: same hits, scores and order as today for the same scenes and query. A spec compares the two on a fixture crew.
- The embedding call for the query text stays as it is.

## Acceptance

- A spec shows a recall over a fixture crew reads no scene files: an fs spy counts `read-scene` / slurp calls under `episodes/` and expects zero.
- A spec shows a second query reuses the cached index, and a rewritten index is re-read.
- A spec shows ranking parity with the current implementation.
- `isaac recall` and recall on open still work against an index built before this change: rebuild it, or fall back with a warning telling the operator to run `isaac episodes index --rebuild`.
- `bb ci` passes.

## Ungated

A performance change with unchanged behavior: there's no feature scenario to baseline. The specs above are the contract, and verification is by reviewer.

## Sizes measured (2026-12-10)

Largest crew: 5,893 scenes, 10 MB of scene text, about 104 distinct words per scene, a 29,000-word vocabulary. Its index today is 1.3 MB of `index.edn` plus 58.6 MB of `vectors.json` (9,180 rows × 1,536 dims), and every recall re-parses all of it.

- **Adding words:** a per-scene word set is about 600k entries. As term ids against a shared vocabulary that's about 3 MB; as strings, 5–6 MB. Gist and end time add about 1 MB. So roughly +5–10% on the index, and much less than the 10 MB of scene files it stops reading.
- **The bigger cost is the vectors.** Parsing 58.6 MB of JSON on every recall is likely the largest single cost. The in-memory cache matters as much as dropping the scene reads. Prefer a compact vector format (binary ints, or JSON written once and cached parsed) over adding to the JSON.
- **Memory:** the cached vectors for that crew are about 56 MB of int arrays. Cache per crew, keyed to the index files.


## Implementation (2026-12-10)

- `isaac-episodes` branch `bean/isaac-7pe8`, commit `1a2d5e6`: index stores all sealed scenes (including routine), token sets, document frequencies, gist, episode id and end time; query scores from index only. Parsed vector/lexical data cached by filesystem/root/crew with both files' modification stamps and sizes; writer invalidates cache. Old index reports `:stale-index` with `isaac episodes index --rebuild` guidance.
- Specs cover zero episode reads, cache reuse and rewrite invalidation, lexical scoring/ranking parity (including routine scenes), seal updates and legacy index. `bb ci` passed (106 feature examples, 0 failures); `bb bean-gate verify isaac-7pe8` exited 2: no feature baseline.
- Ready for independent review. Implementation remains on bean branch; no isaac source changes.
