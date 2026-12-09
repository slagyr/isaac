---
# isaac-n15t
title: 'isaac-lido: make the intermittent CI failures deterministic'
status: completed
type: task
priority: normal
tags:
    - lido
created_at: 2026-12-09T14:47:53Z
updated_at: 2026-12-09T17:06:31Z
---

## Why

Micah, 2026-12-09: "please write up" the intermittent test failures. Over 2026-12-08/09 isaac-lido CI failed and passed on rerun several times, which costs a rerun per release and hides real failures (a real one was missed on 2026-12-08, ded83e8).

Seen failing intermittently:
1. `spec/isaac/lido/http_spec.clj` "slash command dispatch publishes the bridge's answer as a named command and leaves ordinary turns alone" (expected "model", got nil). `message-handler` hands each message to `agent/dispatch!` on its own thread, so the two charges can land in either order; the spec spins a counter (`(loop [remaining 100000] ...)`) as a wait and then assumes the slash command is `(first @charges)`.
2. `bb browser-spec` "renders the session list loaded from the API" (`loaded-state` has no sessions). `spec-browser/isaac/lido/browser_harness.cljs` `start!` waits on `::loaded #(seq (:crews %))` and records the state, but the session list loads separately and may not have arrived.
3. `bb browser-spec` "loads earlier messages near the top without jumping": 1px off on Linux (now tolerated within 1px, 2026-12-09); "keeps the first crew close to the header…" and "one-pixel wheel up…" also failed in a CI run on 2026-12-08 (that one was a real CSS bug, but check they aren't order- or timing-dependent).
4. The browser-spec harness runs its async flows (history, rejection, creation, stream reconnects) against one shared store and page: a stream retry or turn-end reload from an earlier flow can land during a later one (seen 2026-12-08 while writing the split-view reload spec).

## Design

- (1) Find each charge by its text, not its position, and wait on a deadline (e.g. poll every 5 ms up to 2 s) instead of a spin count.
- (2) Wait for what the spec reads: crews and the session list (and anything else `loaded-state` is checked for).
- (4) Each harness flow cancels the stream retry and bumps the stream generation it leaves behind before the next flow starts (or the harness gives each flow a fresh store), so no flow sees another's reloads.
- No sleeps added to fix timing; no test deleted or loosened beyond the existing 1px scroll rounding.

## Acceptance

- [ ] The four causes above are fixed as designed (or a better fix, with the reason in the bean).
- [ ] `bb ci` passes 10 times in a row locally (`for i in $(seq 10); do bb ci || break; done`).
- [ ] CI passes 5 consecutive `workflow_dispatch` runs on main (`gh workflow run "CI Tests"`), with the run ids in the bean.


## Implementation notes (2026-12-09)

- On isaac-lido `bean/isaac-n15t` at 5ef2bb2: slash and ordinary dispatch assertions await their own charge by `:input` using 2-second promise deadlines, independent of thread arrival order. The session-search spec now also waits for its dispatched turn before leaving the thread-local stub, removing the uncaught background exception on teardown.
- Browser loaded snapshot waits for both crews and sessions. Before changing flows (opening, creating, capturing history, rejection), the harness invalidates the prior stream generation, cancels its retry and reader; no late stream callback can reload a later flow. The scroll layout assertions were reviewed: they use local, fresh DOM nodes and synchronous geometry/scroll events; the pre-existing 1px history rounding tolerance remains unchanged.
- `bb ci` passed 10 consecutive local runs (logs `/tmp/isaac-n15t-ci-1.log` through `-10.log`). `bb bean-gate verify isaac-n15t` exited 2: no feature baseline. Five workflow_dispatch runs on *main* must happen after the verifier lands the implementation; no main CI run ids yet.



## Verification (2026-12-09)

PASS: rebased work tree 4483eff against origin/main 29e19c2, no feature-file edits or @wip changes in the bean commit. Verified deadline-based per-input dispatch assertions, crews-and-sessions snapshot, stream generation/retry/reader invalidation between browser flows, and unchanged scroll assertions/tolerance. Fresh bb ci passed 10 consecutive local runs (verifier logs /tmp/isaac-n15t-review-ci-1.log through -10.log); the expected ghost-widget 404 diagnostic is asserted by the existing browser spec.

CI Tests: five consecutive successful workflow_dispatch runs on main SHA 1403beba241bad7e9ccc91e698ed168681ba4e15: 48356058612, 48356363794, 48356616203, 48356910169, 48357174237.

## Landed on main (2026-12-09)

main-sha: isaac-lido 1403beba241bad7e9ccc91e698ed168681ba4e15
