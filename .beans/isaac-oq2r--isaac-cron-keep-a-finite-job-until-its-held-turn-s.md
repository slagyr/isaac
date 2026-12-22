---
# isaac-oq2r
title: 'isaac-cron: keep a finite job until its held turn settles (deferred :at run loses its reply)'
status: draft
type: bug
created_at: 2026-12-22T17:25:02Z
updated_at: 2026-12-22T17:25:02Z
blocked_by:
    - isaac-jyih
---

Approved to draft: Micah, 2026-12-22.

## Problem
A one-shot `:at` job deferred behind a busy session loses its reply: the job leaves the config as soon as it fires, so the later settle finds no held id. From reading the code, the last run of a COUNT/UNTIL rule does the same.

Source: the isaac-27hr/jyih planning subagent reproduced the `:at` case in scratch (2026-12-22); the COUNT/UNTIL case is unreproduced. Not independently re-run.

## Proposed fix
Remove a finite job only once its held turn has settled.

## Before baselining
- Confirm the root cause on isaac-cron main once isaac-jyih has landed.
- Reproduce the COUNT/UNTIL case.
- Write `@wip` scenarios.
