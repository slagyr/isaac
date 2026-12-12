---
# isaac-asa1
title: A turn held as its session goes idle is not started until another turn runs in that session (34-minute hang)
status: completed
type: bug
priority: high
tags:
    - turns
created_at: 2026-12-12T00:02:44Z
updated_at: 2026-12-12T01:27:09Z
---

Repo: probably **isaac-agent** (turn queue, sessions); not confirmed. Draft: the cause is not confirmed in code and there are no scenarios yet.

Reported 2026-12-11 by another agent's session; passed on by Micah. Names below are placeholders for the real session and machine.

## What happened (deployed host, 2026-12-11, all times UTC)

Session `feature-work-639` (a worker crew), driven by a Foreman machine.

- 18:26:19 the session's `revise` turn ended by cycle limit (`:turn/ended :ended-by :cycle-limit`, 102 requests). Its reply parsed as `conflict`, so Foreman moved the instance to a stalled state and submitted an alert turn to the SAME session. A `resume` signalled over HTTP soon after submitted a `revise` turn to that session too (exact time not checked).
- Both turns were accepted and then sat held (two held turns were reported for the session). Nothing ran in that session for about 34 minutes.
- 19:00:14 and 19:00:16 unrelated turns ended in other sessions.
- 19:01:11 the first held turn in the session ran and ended normally; the second followed.

Nothing was lost; the turns ran in order once woken. What woke them was not established: the reporter's reading of the log is that another turn ran in the session. The cost was 34 minutes of a pipeline standing still with no error and no stall event.

## Suspected cause (not confirmed in code)

A turn submitted to a session at the moment that session's running turn is ending is put on hold behind it, and the release that should start the next held turn has already fired, or never fires, for that session. The held turns are then only started when something else runs a turn in the session. Cycle-limit endings may matter: the ending turn's own reply produced the Foreman event that submitted the next turn, so the submit races the session going idle.

## Wanted

- A held turn for an idle session starts without outside help. A test: end a turn (by reply and by cycle limit) and submit another to the same session from the turn-ended observer; the second starts.
- A safety net: a held request whose session has had no running turn for N seconds is started, and that is logged as a warning with the session and request id.
- `isaac turns` shows how long each request has been held.

## Evidence

The server log on the deployed host (`~/.isaac/logs/server.log`), lines about 87761 to 93798 (18:26:19Z to 19:01:11Z), filtered by the session. The Foreman instance's history (`isaac foreman status <machine> <id>`).

## Ungated

Dispatched without scenarios on Micah's word (2026-12-11: "you can just dispatch it"). The worker confirms the cause in code first and notes it here; if the cause is not the one suspected, say so before fixing.

## Exceptions

The worker may add new scenarios and new feature files for this bug in the module that owns the turn queue, and may add the steps they need. Existing scenarios are not to be changed.

## Acceptance

The first wanted item is fixed and held by a scenario or spec that fails before the fix: a turn submitted to a session from the turn-ended observer of that session's ending turn (ended by reply, and ended by cycle limit) starts without another turn running. The safety net and the held time in `isaac turns` are built too, or split into their own beans with a note here saying why. `bb spec` and `bb features` green in every module touched.


## Investigation (2026-12-12)

The suspected lost wake is not confirmed. The deployed durable turn record `38276c3d` (revise) was claimed at 18:10:46Z and stayed `:running` until 19:00:30Z, even though its drive logged `:turn/ended :cycle-limit` at 18:26:19Z. The two later requests (`19b76db9`, `05c9c68e`) were submitted at 18:26:32Z and 18:26:49Z, while that earlier turn was still running; they started at 19:00:34Z and 19:01:18Z after it completed. Therefore these requests did NOT land in an idle session and were not waiting for a lost release: the previous turn had not returned from post-turn finalization (likely its synchronous Foreman observer). The fix needs to make the observer-triggered enqueue/release robust and investigate that long-running observer before attributing this particular hang to queue wakeup. Code: `isaac-agent/src/isaac/agent/drive/turn.clj:860-867`, `bridge/core.clj:370-400`, `turn/worker.clj:168-191`.


## Checkpoint (2026-12-12)

Done: `isaac-agent` bean branch `bean/isaac-asa1` commit `40a0490` pushed. Added observer-submitted follow-on spec (reply/cycle-limit), overdue idle-hold warning and recovery feature, and HELD FOR column/spec. Focused specs 43 examples green; full bb features 1047 examples green (1 pre-existing pending), focused new feature green. Investigation confirms reported 34-minute wait was *not* an idle-session lost wake: durable turn 38276c3d remained :running until 19:00:30 despite its drive ending at 18:26:19, so the queued turns were correctly blocked. Next: strengthen the regression around actual bridge/drive observer finalization rather than a mocked dispatch; check whether an extended synchronous observer can safely release earlier without racing; verify full `bb spec && bb features`, gate then ungated close. Resume at `isaac-agent-asa1/spec/isaac/agent/turn/worker_spec.clj:47` and `isaac-agent-asa1/src/isaac/agent/bridge/core.clj:370`.


## Checkpoint (2026-12-12, second)

Done: `isaac-agent` branch `bean/isaac-asa1` pushed through `f5b26a4`; `turn.submit/submit!` now nudges the started worker immediately after a durable, non-duplicate acceptance, including from ending observers; worker release and periodic sweep retry busy sessions. Specs cover a real drive completion (reply/cycle-limit), observer-submitted follow-on, idempotent nudge, overdue hold recovery, and no warning on cancelled/running requests. `isaac turns list` includes HELD FOR. `bb ci` 2375 specs green, 1047 features green with 1 pre-existing pending; last focused specs 46 green, focused new feature green. Gate exit 2 (ungated). Next: review/strengthen the safety-net log semantics and feature coverage for CLI hold time; rerun suites after changes, update bean with verification evidence and ungated close. Resume at `isaac-agent-asa1/features/turn/idle_held.feature:1`, `isaac-agent-asa1/spec/isaac/agent/turn/worker_spec.clj:73`, `isaac-agent-asa1/src/isaac/agent/turn/worker.clj:292`.


## Implementation and validation (2026-12-12)

Implemented on `isaac-agent` branch `bean/isaac-asa1` through `83c39cf`. Direct durable submission now wakes the started turn worker; a busy session is retried by release/periodic tick. Specs drive the real turn end observer for both :reply and :cycle-limit and ensure its submitted follow-on runs with no subsequent turn or scheduled interval. An overdue held request is claimed on an idle session by the existing scheduler sweep and logs `:turn.queue/idle-held` (session and id); the warning happens only after claim, never for a cancelled record. `isaac turns list` shows HELD FOR. Two new feature scenarios cover idle recovery/warning and CLI age. `bb ci` in isaac-agent: 2378 specs/5211 assertions green; 1048 features/2605 assertions green (one existing pending in compaction_mid_turn). Gate: `bb bean-gate verify isaac-asa1 --dir isaac-agent=../isaac-agent-asa1` exited 2 (no feature-baseline). Root cause of *reported* 34-minute wait was NOT idle-session lost wake: prior durable request remained :running until 19:00:30Z after logging turn ended at 18:26:19Z, thus new requests correctly waited. Exact blocking finalization step needs separate instrumentation and correction; filed follow-up isaac-idq7. No unsafe early release of the session while its first turn still finalizes.


## Verification failed (2026-12-12)

Reviewed clean detached isaac-agent bean/isaac-asa1 at 83c39cf; working tree clean (the shared isaac-agent checkout is dirty, so review and tests used a separate clean worktree). bb spec: 2378 examples, 0 failures, 5211 assertions. bb features: 1048 examples, 0 failures, 2605 assertions, 1 pre-existing pending. The new feature file has no @wip; only a new feature file was added. Foundation pin 8658ba92 is reachable from origin/main.

Acceptance regression is missing: both claimed observer-follow-on cases already PASS on pre-fix origin/main cce0e2a when running the new spec against old production code. Reproduce in a detached origin/main worktree by copying bean-branch spec/isaac/agent/turn/worker_spec.clj into it, then running `bb spec spec/isaac/agent/turn/worker_spec.clj:50 -f documentation` (1 example, 0 failures, 2 assertions) and `bb spec spec/isaac/agent/turn/worker_spec.clj:72 -f documentation` (1 example, 0 failures, 6 assertions). The :50 case manually invokes `sut/tick!` in the fake observer, and the :72 real-observer case is already handled by existing release logic. The only red pre-fix case is :109, which calls turn-submit/submit! from an idle session WITHOUT a turn-ended observer, so it does not establish the required reply/cycle-limit observer regression. Add an observer-submitted reply/cycle-limit regression that actually fails without the production fix (or clarify the scope with the planner), then re-run bb spec and bb features. Do not mark completed or land until this explicit acceptance is met.

## Verification retry (2026-12-12)

Observer regression now runs an actual first turn with :origin {:kind :subagent :parent "bridge"}, which defers the bridge drain. The real ending observer submits a second turn to the same session. Both reply and cycle-limit cases pass on bean branch 6d8b6d3 without any manual tick after submission, but fail on origin/main cce0e2a with the same new spec (expected both turns, got only First for each; bb spec spec/isaac/agent/turn/worker_spec.clj:72). This isolates the wake on durable submit; without the fix the queue remains held until another tick. After the change, bb spec: 2378 examples, 0 failures, 5210 assertions; bb features: 1048 examples, 0 failures, 2605 assertions, 1 pre-existing pending. A concurrent bb spec run failed the unrelated under-one-second 2000-session timing test, which passed alone and on the sequential full rerun. bb bean-gate verify isaac-asa1 --dir isaac-agent=../isaac-agent-asa1 exited 2: no feature-baseline. Implementation remains on pushed isaac-agent bean/isaac-asa1 branch; verify before landing.



## Landed on main (2026-12-12)

main-sha: isaac-agent 91669e9aec93b9e795027f63f275ac3e35198041

Verification: clean detached worktree of bean/isaac-asa1 (6d8b6d3), rebased on origin/main cce0e2a without conflicts. New observer regression (worker_spec.clj:72) fails against pre-fix cce0e2a for both :reply and :cycle-limit (expected First, Second; got First), passes with fix. Sequential full bb spec: 2378 examples, 0 failures, 5210 assertions; bb features: 1048 examples, 0 failures, 2605 assertions, one pre-existing pending. New feature file only, no @wip; foundation pin 8658ba92 reachable from foundation origin/main. Squash tree matches tested branch. Reported 34-minute finalization hang is separately tracked by isaac-idq7.
