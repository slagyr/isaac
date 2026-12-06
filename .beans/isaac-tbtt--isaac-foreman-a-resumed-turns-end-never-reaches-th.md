---
# isaac-tbtt
title: 'isaac-foreman: a resumed turn''s end never reaches the instance (Foreman watches the old request id)'
status: draft
type: bug
tags:
    - foreman
created_at: 2026-12-06T23:07:46Z
updated_at: 2026-12-06T23:07:46Z
---

## Why

When a server restart interrupts a Foreman work turn, the turn resumes under a new request id. Foreman keeps watching the original id, so the resumed turn's end (and its `event:` line) never reaches the instance.

Seen 3 times:
- tono-f105: turn 5ef6fef4 resumed as 1800d319, finished OK 2026-11-16; Foreman still shows `working`.
- isaac-yj4t: ea8c445b resumed as 69566b19 (2026-12-06).
- isaac-2k7h: resumed turn ended with `event: landed` (a45ce23 on main, bean completed); Foreman went `working -> stalled` via observer, then logged `unhandled: foreman/turn-ended`.

## Root cause

Not confirmed. Likely: the resume path assigns a new request id without re-keying Foreman's pending-turn record.

## Expected

A resumed turn is the same pending action: Foreman follows the new id and applies the turn's final event as normal.
