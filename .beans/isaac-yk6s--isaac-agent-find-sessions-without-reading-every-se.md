---
# isaac-yk6s
title: 'isaac-agent: find sessions without reading every session, and cache the session index'
status: completed
type: task
priority: normal
created_at: 2026-12-10T14:55:34Z
updated_at: 2026-12-10T15:25:20Z
---

Finding a session must never read every session on disk. On 2026-12-10, after isaac-ilfg made `sessions list` check each session's turn marker, `isaac sessions list --in-flight` ran for minutes on a store with about 6,000 sessions across 25 crews. The cause is in `isaac.agent.session.store.impl-common/locate-session` and what it calls.

## What happens today

- `read-index` parses the whole `sessions/index.edn` (id → `{:crew :updated-at}`) on every call. Nothing is cached.
- `locate-session` reads that index. On a miss, or a row it can't confirm, it falls back to `scan-session-dirs`, which reads every `session.edn` under the root. A miss for an id that isn't a session (nil, blank, a synthetic key) pays that scan every time. isaac-csq1 guards some of these, not all.
- Callers that look up many sessions (`sessions list`, flight badges, marker checks) multiply this: N lookups × parsing an N-entry index.

## Wanted

1. **Locate by path, not by scan.** A session lives at `sessions/<crew>/<id>/session.edn`.
   - `locate-session` uses the index row when present and confirmed by one `exists?`.
   - Otherwise it checks `sessions/<crew>/<id>/session.edn` for each crew directory (one listing of `sessions/`, then one `exists?` per crew), and repairs the index row on a hit.
   - It never reads all `session.edn` files.
2. **Full scans only on request.** `scan-session-dirs` runs only from an explicit repair path (for example `isaac sessions repair-index`), never from a lookup, a list, a marker check or a cancellation check.
3. **Cached index.** Parse `sessions/index.edn` once per process and reuse it until the file's modification time or size changes. Writers update the cache along with the file.
4. **Bulk callers read once.** `sessions list` (with or without `--in-flight`, `--crew` or `--tag`) reads the index once and does no per-session index parse.

## Acceptance

- A spec with an fs spy: `locate-session` for a missing id reads no `session.edn` and performs at most one `exists?` per crew. A hit costs one index read (cached) plus one `exists?`.
- A spec: N lookups parse `index.edn` once while it is unchanged, and re-parse after it changes.
- A spec: `sessions list` over a 2,000-session fixture reads `index.edn` once and finishes well under a second in the JVM spec run.
- A spec: the repair command rebuilds the index from disk.
- No other code path calls `scan-session-dirs`: a spec or lint greps for callers.
- `bb ci` passes.

## Ungated

A performance change with unchanged behavior: the specs are the contract, and verification is by reviewer.

## Work checkpoint (2026-12-10)

Done: `isaac-agent` branch `bean/isaac-yk6s` at b8cd699 pushed. Indexed lookups check one path; misses probe one path per crew, never scan sidecars. Index cache uses filesystem identity/path + mtime/size; writes refresh cache. Bulk lists and marker checks read index; explicit `sessions repair-index` rebuilds and drops deleted rows. Flat-layout compatibility retained. Tests: `bb ci` green (2337 specs / 5120 assertions; 1035 features / 2588 assertions, one pre-existing pending); JVM 2,000-session listing benchmark <1s at `spec/isaac/agent/session/store/sidecar_impl_spec.clj:222`; grep confirms `scan-session-dirs` has only `repair-index!` as caller. `bb bean-gate verify isaac-yk6s` exits 2: no feature-baseline (ungated). Ready for reviewer; status remains in-progress, tagged unverified. Resume from `spec/isaac/agent/session/store/impl_common_spec.clj:185` if an index regression is identified.



## Landed on main (2026-12-10)

main-sha: isaac-agent 49a92c60bbc5f10c112ede9e14f0e113a6434d9f

Verification: clean review worktree at b8cd699; bb ci 2337 specs/5120 assertions and 1035 features/2588 assertions (one unrelated pending), all zero failures. JVM sidecar spec: 47 examples/133 assertions, zero failures; 2,000-session list timing assertion passed. No feature edits; scan-session-dirs has only repair-index! caller in src. Foundation pin 8658ba9 reachable from origin/main.
