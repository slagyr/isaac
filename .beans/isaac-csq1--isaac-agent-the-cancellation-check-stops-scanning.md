---
# isaac-csq1
title: 'isaac-agent: the cancellation check stops scanning every session folder'
status: completed
type: bug
priority: normal
created_at: 2026-12-10T04:37:19Z
updated_at: 2026-12-10T06:09:50Z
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


## Implementation notes (2026-12-10)

isaac-agent branch `bean/isaac-csq1`, commit `ef99c78`: cancellation polling uses index-only marker lookup (no directory scan for nil, blank, or unknown keys); regular session lookup throttles negative scans per filesystem/root/id to one every 5 seconds. Episode segmentation already omits `:session-key`, so it explicitly has no session to cancel; the nil-key poll now skips the store. In-memory cancellation still takes the existing 50 ms polling path; remote disk cancellation remains available for indexed sessions.

TDD: cancellation directory-scan spy failed before fix and passed after; repeated unknown lookup failed at 40 scans and passed at one; 2 s HTTP call with unknown key and prompt in-memory cancel specs pass. `bb ci`: 2229 specs, 0 failures; 1029 feature examples, 0 failures, 1 pre-existing pending. `bb bean-gate verify isaac-csq1`: exit 2, no feature-baseline. Implementation remains on branch for reviewer.



## Repair (2026-12-10)

isaac-agent `bean/isaac-csq1` at `3bc0cee`: introduced injectable `-scan-now-ms` clock and deterministic specs for retry exactly at five seconds, no early retry, and successful discovery/index repair after a cached miss expires. Focused impl-common spec: 44 examples, 0 failures. `bb ci`: 2231 specs, 0 failures; 1029 features, 0 failures, 1 pre-existing pending. `bb bean-gate verify isaac-csq1`: exit 2 (no feature-baseline). Implementation stays on bean branch for reviewer.

## Verification failed (2026-12-09)

HEAD: isaac-agent ef99c78fc292635e6bd4effdb43fe4049aefcd45 (bean/isaac-csq1); isaac 1eed2b22d6350ade10c2ce6634f9375ebdeaea75.
Working tree: clean in isolated isaac-agent review worktree and isaac beans checkout; shared isaac-agent checkout has a pre-existing modification to features/turn/turn_queue.feature and was not used.

Blocking test-quality smell: new scan-for-session in src/isaac/agent/session/store/impl_common.clj:439 reads System/currentTimeMillis directly without an injectable clock; the new spec in spec/isaac/agent/session/store/impl_common_spec.clj:136-146 only asserts immediate consecutive misses, and cannot exercise expiry/retry after five seconds deterministically. This is the verify command Pass A hidden-time-dependence pattern with no inline justification or bean ## Exceptions. Inject time or document a justified exception; cover expiry/retry (and ideally successful recovery after a miss).

Evidence: bb ci on ef99c78 exit 0 (2229 specs, 0 failures; 1029 features, 0 failures, 1 pre-existing pending). No feature files in implementation diff; new tests have assertions. No implementation was landed on main because verification failed. Full suite output includes existing structured logs and CLI greeting; no new stray println identified in the implementation diff. Historical informational Thread/sleep matches: spec/isaac/agent/tool/registry_spec.clj:241, spec/isaac/agent/tool/tools_steps.clj:244,678, spec/isaac/agent/bridge/dispatch_spec.clj:87.



## Landed on main (2026-12-10)

main-sha: isaac-agent 39105608db5070c25544cd155e8d0bfdca0ffca9

Verification: rebased bean/isaac-csq1 onto origin/main d76d0cb; bb ci green on rebased tree (2231 specs, 0 failures; 1029 feature examples, 0 failures, 1 pre-existing pending). Cancellation/unknown-key scan specs and deterministic five-second retry/index repair specs pass. No feature changes; foundation pins reachable from origin/main. Ignored .verify-baseline.edn seeded with this run for subsequent local comparisons. Historical Thread/sleep smells outside diff: registry_spec.clj:241, tools_steps.clj:244,678, dispatch_spec.clj:87.
