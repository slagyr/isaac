---
# isaac-pwj9
title: 'isaac-agent: a cron prompt never joins a running turn (deferred reply is lost in :join mode)'
status: draft
type: bug
created_at: 2026-12-22T17:25:02Z
updated_at: 2026-12-22T17:25:02Z
blocked_by:
    - isaac-27hr
---

Approved to draft: Micah, 2026-12-22.

## Problem
In the default `:join` mid-turn mode, a cron run that hits a busy session is absorbed by the running turn. No separate reply exists, so nothing is delivered and the job stays `deferred` until its next tick.

Source: the isaac-27hr/jyih planning subagent reproduced it in scratch (2026-12-22); not independently re-run. The isaac-jyih scenarios at `features/deferred.feature:46` and `:73` set `mid-turn-input :queue` for this reason.

## Proposed fix
A cron-origin prompt never joins a running turn; it waits and runs as its own turn, whatever the `mid-turn-input` mode.

## Before baselining
- Confirm the root cause on current isaac-agent main.
- Decide whether other unattended origins (timer, hook) need the same rule.
- Write `@wip` scenarios.
