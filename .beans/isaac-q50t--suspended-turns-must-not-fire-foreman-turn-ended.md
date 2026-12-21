---
# isaac-q50t
title: Suspended turns must not fire Foreman turn-ended
status: in-progress
type: bug
priority: normal
created_at: 2026-12-21T16:14:12Z
updated_at: 2026-12-21T16:20:40Z
---

A server restart suspends in-flight turns (`turn/ended :ended-by :suspended`) and boot resume re-runs them with the same observers. But `isaac.agent.drive.observer/outcome` classifies a suspended result as `:ok`, so Foreman's `turn_observer` sees an ordinary turn end with no event line and fires `:foreman/turn-ended`. A healthy instance lands in `stalled` / `stalled-building` on every restart (seen 2026-12-21 15:45:36Z on isaac-9dqz and isaac-mqdl).

## Scope
- isaac-agent: `observer/outcome` returns `:suspended` when the turn ended by suspend (`:ended-by :suspended` or `:stopReason "suspended"`).
- isaac-foreman: `turn_observer/on-turn-ended` on `:suspended` emits nothing and keeps its pending state, so the resumed turn (same request id) decides. No other observer treats `:suspended` as failure.

## Acceptance
- `@wip` scenario "a turn suspended by a server shutdown is not a turn-ended" in isaac-foreman `features/foreman/turn_outcomes.feature` passes with `@wip` removed. No other .feature changes.

## Leftovers
- Resumed turn's final event was not seen by Foreman for isaac-mqdl at 15:57:18Z. `resume.clj` carries observers and isaac-agent `resume_observers.feature` covers it, so cause unknown. Not in scope: if it reproduces after this fix, file a bean.

feature-baseline: isaac-foreman 82531d6f6a5d4f793ffb0ea0a25038e48042cb19
feature-blob: isaac-foreman features/foreman/turn_outcomes.feature 50b22c35ed014a1b99b811e6d414495c58fc21ba



## Implementation checkpoint

The Agent and Foreman observer regression specs failed before the fix and pass after it. The shutdown scenario fails against the old Agent pin and passes against the Agent worktree with the fix. The observer audit also found that Lido would report a suspended child as failed; its observer now waits for completion and its CI passed. The full Agent suite caught a 403 fixture actually exercising retry parking; the terminal-error test now uses a non-retryable 400. Next: finish the rebased suites, land Agent, repin downstream to its landed SHA, and re-run the gate on the squash commits.
