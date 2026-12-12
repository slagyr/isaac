---
# isaac-asa1
title: A turn held as its session goes idle is not started until another turn runs in that session (34-minute hang)
status: in-progress
type: bug
priority: high
tags:
    - turns
created_at: 2026-12-12T00:02:44Z
updated_at: 2026-12-12T00:08:45Z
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
