---
# isaac-1uk7
title: 'isaac-cron: a job can report its own run as failed (fail-when) and still deliver'
status: draft
type: feature
priority: high
tags:
    - cron
created_at: 2026-12-11T16:58:04Z
updated_at: 2026-12-11T16:58:04Z
---

Repo: **isaac-cron**.

## Problem
A cron run counts as `:succeeded` whenever the turn returns non-empty text with no error (`successful-turn?` in `isaac.cron.service`, deployed d13d04e). A job whose own work failed has no way to say so. The Tonotop harden sweep (ratchet, `tono-harden-sweep`) stopped on a dirty tree for about 70 days, measured nothing, and logged `:last-status :succeeded` every morning.

The only lever a prompt has today is an empty reply. That marks the run `:failed`, but the reason recorded is "empty assistant reply" and the report is never delivered. That's wrong both ways.

## Want
A job can tell the scheduler that the run failed while its report is still delivered.

Draft shape, open to review: an optional job key `:fail-when` holding a regex, tested against the first line of the reply. If it matches, the run is `:last-status :failed`, `:last-error` is that first line, `:cron/job-failed` is logged with `:outcome :reported`, and the reply is still enqueued to `:comm`/`:to`.

The first user is `tono-harden-sweep`, with `fail-when: "^❌ .*FAILED"`. Its prompt already emits that line when it measured nothing (changed 2026-12-11).

## Acceptance (draft)
- When a job sets `:fail-when` and the reply's first line matches, the job state is `:failed` with that line as the error, and the reply is still delivered.
- When the reply doesn't match, the job state is `:succeeded`, exactly as today.
- A job without `:fail-when` behaves exactly as it does today.
