---
# isaac-q50t
title: Suspended turns must not fire Foreman turn-ended
status: in-progress
type: bug
priority: normal
created_at: 2026-12-21T16:14:12Z
updated_at: 2026-12-21T17:09:02Z
---

A server restart suspends in-flight turns (`turn/ended :ended-by :suspended`) and boot resume re-runs them with the same observers. But `isaac.agent.drive.observer/outcome` classifies a suspended result as `:ok`, so Foreman's `turn_observer` sees an ordinary turn end with no event line and fires `:foreman/turn-ended`. A healthy instance lands in `stalled` / `stalled-building` on every restart (seen 2026-12-21 15:45:36Z on isaac-9dqz and isaac-mqdl).

## Scope
- isaac-agent: `observer/outcome` returns `:suspended` when the turn ended by suspend (`:ended-by :suspended` or `:stopReason "suspended"`).
- isaac-foreman: `turn_observer/on-turn-ended` on `:suspended` emits nothing and keeps its pending state, so the resumed turn (same request id) decides. No other observer treats `:suspended` as failure.

## Acceptance
- `@wip` scenario "a turn suspended by a server shutdown is not a turn-ended" in isaac-foreman `features/foreman/turn_outcomes.feature` passes with `@wip` removed. isaac-agent `features/turn/observers.feature` "the lookout reports a failed turn's outcome" scripts a non-retryable 400 (planner change, isaac-agent main): a 403 is an auth retry that parks as suspended, so it is not a failure. No other .feature changes.

## Leftovers
- Resumed turn's final event was not seen by Foreman for isaac-mqdl at 15:57:18Z. `resume.clj` carries observers and isaac-agent `resume_observers.feature` covers it, so cause unknown. Not in scope: if it reproduces after this fix, file a bean.




## Implementation checkpoint

The Agent and Foreman observer regression specs failed before the fix and pass after it. The shutdown scenario fails against the old Agent pin and passes against the Agent worktree with the fix. The observer audit also found that Lido would report a suspended child as failed; its observer now waits for completion and its CI passed. The full Agent suite caught a 403 fixture actually exercising retry parking; the terminal-error test now uses a non-retryable 400. Next: finish the rebased suites, land Agent, repin downstream to its landed SHA, and re-run the gate on the squash commits.



## Held (awaiting planner, 2026-12-21)

The Foreman shutdown scenario and all 94 Foreman feature examples pass with the Agent worktree on Java 21. The bean gate passes. Agent specs pass (2,460 examples); its feature suite has one contract failure: `isaac-agent/features/turn/observers.feature:26` scripts an HTTP 403 and expects `turn ended (error ...)` at line 35. Agent classifies that 403 as a provider-auth retry and parks the turn with `:stopReason "suspended"`. This bean explicitly requires `:suspended` for that result and says no observer should report it as a failure. It also prohibits changing any other feature. Changing the shared step or reporting a false failure would hide the conflict.

Planner action: change this failed-turn fixture to a non-retryable HTTP 400 (the existing error assertion then remains meaningful), or explicitly revise the accepted contract. Then rerun Agent `bb ci` and resume landing. The Agent, Foreman, and Lido fixes are pushed on their `bean/isaac-q50t` branches; nothing was pushed to module main. Lido CI and its 124 features against the Agent worktree passed.

feature-baseline: isaac-foreman 82531d6f6a5d4f793ffb0ea0a25038e48042cb19
feature-blob: isaac-foreman features/foreman/turn_outcomes.feature 50b22c35ed014a1b99b811e6d414495c58fc21ba

## Planner resolution 2026-12-21
Fixture changed on isaac-agent main (fe6936e): lookout failed-turn scenario now scripts a 400. Rebase bean/isaac-q50t in isaac-agent onto main, rerun bb ci, land. Re-baselined on the foreman scenario only (bean-gate baselines @wip files only; the agent fixture change is already on main).


## Held (awaiting planner, 2026-12-21)

Agent `bb ci` passed on Java 21 with the planner's HTTP 400 fixture: 2,460 specs and 1,089 feature examples, zero failures, one unrelated pending mid-turn compaction example. The tested tree is pushed as `isaac-agent` `bean/isaac-q50t` at `78d0369`. The Foreman feature diff still removes only `@wip`.

`bb bean-gate verify isaac-q50t --dir isaac-foreman=../isaac-foreman-q50t` exits 1 against the intended branch:

> isaac-q50t bean-gate: FAIL (1) — isaac-foreman @ HEAD 6a26c1d (branch bean/isaac-q50t)
>
> FAIL contract line removed or edited in 846706b: - `@wip` scenario "a turn suspended by a server shutdown is not a turn-ended" in isaac-foreman `features/foreman/turn_outcomes.feature` passes with `@wip` removed. No other .feature changes.

Planner commit `846706b` changed the frozen acceptance line and re-added the exact same baseline/blob lines. The gate opens a new contract window only when a commit introduces a distinct gate line. Planner action: record a fresh baseline with the explicit shutdown scenario selector (`isaac-foreman:features/foreman/turn_outcomes.feature:154` at current Foreman main), preserving previous contract lines, and confirm the gate passes against the bean branch before redispatching. No implementation was pushed to module `main`; all three bean branches remain available. Once the gate passes, resume landing Agent, then repin and run `bb ci` in Foreman and Lido before landing them.

feature-baseline: isaac-foreman 82531d6f6a5d4f793ffb0ea0a25038e48042cb19
feature-blob: isaac-foreman features/foreman/turn_outcomes.feature 50b22c35ed014a1b99b811e6d414495c58fc21ba 154

## Verification

The explicit shutdown-scenario baseline passes. Java 21 `bb ci` passed for Agent (2,460 specs, 1,089 feature examples, one pre-existing pending compaction example), Foreman (130 specs, 94 feature examples including the shutdown regression), and Lido (238 specs, 124 feature examples, 223 browser specs). Foreman and Lido were tested with their pins set to the landed Agent SHA. The gate also passed against the Foreman squash commit.

## Landed on main (2026-12-21)

main-sha: isaac-agent f86b56db769f8d308d6843f1ea5a6e57e7d67aac
main-sha: isaac-foreman b09f2d08a1296d7dad66b88f1c85b9a2caee1c47
main-sha: isaac-lido 148d315e1dd83450f8de0c433b7c7a74b7dafbce
