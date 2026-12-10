---
# isaac-yk6s
title: 'isaac-agent: find sessions without reading every session, and cache the session index'
status: in-progress
type: task
priority: normal
created_at: 2026-12-10T14:55:34Z
updated_at: 2026-12-10T14:56:16Z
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

Done: `bean/isaac-yk6s` at 6b33a18 pushed in isaac-agent. Indexed lookup probes one path, fallback probes crew paths, read-index cached by fs/path mtime+size, writes update cache. Bulk listing and marker checks use index, flat-layout reads remain compatible, `sessions repair-index` explicit. 2,000-session sidecar listing benchmark at `spec/isaac/agent/session/store/sidecar_impl_spec.clj:222` passes JVM; `bb ci` green (2336 specs, 1035 features, one existing pending). Focused index spec green (48 examples). Source grep shows only repair-index! calls scan-session-dirs.
Next: gate exit 2 (ungated). Verify no further regressions and update `unverified` tag on isaac main, commit and push; resume at `spec/isaac/agent/session/store/impl_common_spec.clj:185` if index parse regression emerges.
