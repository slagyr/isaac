---
# isaac-csq1
title: 'isaac-agent: the cancellation check stops scanning every session folder'
status: in-progress
type: bug
priority: normal
created_at: 2026-12-10T04:37:19Z
updated_at: 2026-12-10T05:40:27Z
---

`isaac.agent.llm.http/cancellable-call` checks `bridge/cancelled?` every 50 ms while a model call streams. When there is no real session key, each check scans every session folder and reads its `session.edn`. The episode worker's segmentation calls do exactly that. On 2026-12-10 one segmentation thread had used 10 minutes of CPU in 3 hours scanning about 6,000 session folders, 20 times a second.

## The path

`cancellable-call` (50 ms `deref` loop) → `bridge/cancelled?` → `store/get-turn-marker` → `turn-marker-path-for` → `locate-session` → index miss → `scan-session-dirs`, which reads every `session.edn` under the root.

- `isaac.session.episodes.segment/segment-span!` calls `dispatch/dispatch-chat-stream` with a request that has no `:session-key`.
- `locate-session` repairs the index only when the scan finds the session. An id that isn't a session (nil, blank, or an episode id) misses on every call and pays a full scan every time.

## Wanted

- `cancelled?` with no session key, or a key that isn't a session, answers false without touching disk.
- `locate-session` remembers misses briefly, or never scans for an id that can't be a session. A full scan happens at most once per id per few seconds, not 20 times a second.
- Optionally, the cancellation check reads the in-memory turn first and the disk marker at most about once a second.
- Episode segmentation either passes the backing session's key, so its call can be cancelled with that session, or explicitly opts out of cancellation.

## Acceptance

- A spec: `cancelled?` for nil, a blank id and an unknown id performs no session-dir scan (an fs spy shows no `session.edn` reads).
- A spec: `cancellable-call` running 2 s against an unknown key scans at most once.
- A spec: a real turn's cancellation still stops a streaming call within the current latency, about 50 ms for an in-memory cancel.
- `bb ci` passes.

## Ungated

A performance fix with unchanged cancel behavior: the specs are the contract, and verification is by reviewer.
