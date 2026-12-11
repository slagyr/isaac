---
# isaac-a141
title: 'isaac-foreman: start --event --until exits before the instance reaches a listed state'
status: draft
type: bug
created_at: 2026-12-11T17:22:13Z
updated_at: 2026-12-11T17:22:13Z
---

Repo: **isaac-foreman** (0.9.0).

## Observed (2026-12-11)

Run through the remote CLI against a live server:

    isaac remote <name> -- foreman start isaac-bean-work <id> --event dispatch --data '{:title "…"}' --until landed,stalled,abandoned

It printed

    <id>: queued
    <id>: queued -> working (dispatch)
    work (turn) submitted <request-id>

and exited 0 within about twenty seconds, while the instance was still `working`. The dispatch itself was correct. `foreman watch <machine> <id> --until landed,stalled,abandoned` on the same instance stayed open as it should.

## Leads (planner's reading, not verified)

- `run-action` in `src/isaac/foreman/cli.clj` returns 0 from its `InterruptedException` handler, so an interrupt of the command's thread looks like a clean exit. Something may interrupt the thread once the dispatched turn is submitted.
- The action's own line (`work (turn) submitted …`) reached stdout although the signal is fired under a rebound `*out*`, so the action seems to run on another thread; whatever ends that work may also end the follow.
- `run-watch` follows through a different path and does not show the fault.

## Needs before dispatch

A scenario that reproduces it: start with `--event` and `--until`, where the event's transition fires a turn action, and the command is still open after the turn is submitted. Draft until that scenario is written and baselined.
