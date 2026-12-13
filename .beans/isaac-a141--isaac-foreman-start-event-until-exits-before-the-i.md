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

## Investigation (planner, 2026-12-12)

Not reproduced. Evidence gathered, so the next attempt starts further on:

- **The server log for the one command that showed it** (`:cli/command-started` → `:cli/command-finished`): the command ran 6.5 s (not 20) and finished with `:code 0` and no `:reason`. The connection closed 9 ms *after* it finished. So the client did not drop and the stream was not destroyed: the command function itself returned 0.
- **Timing**: it returned 72 ms after the dispatched turn sent its first model request (`:llm/http-request`). The whole turn start (queue hold, session created, turn accepted, request sent) happened while the command was still running, about 6 s after it began.
- **Only two ways `run-action` returns 0 while following**: `follow!` sees a transition into a listed state (the instance stayed `working`), or the `InterruptedException` handler. No code in isaac-foreman, isaac-agent, isaac-foundation or isaac-cli-server calls `.interrupt` on another thread, apart from the component supervisor at shutdown.
- **An in-process scenario does not show it.** A machine whose event fires a turn action, started with `--event … --until …` in the background, keeps following and exits 0 only when a listed state is reached (passes on main 37c99ef). In that harness the "(turn) submitted" line is swallowed by the rebound `*out*`, as the code says it should be; on the live server it reached the client. That difference is the open clue: on the live server some thread ran `retry!` with the client's `*out*`.
- The dispatched turn runs on a `bound-fn` future started from the command's thread (`isaac.agent.turn.worker/run-record-async!`), so it inherits the command's `*host*`, `*in*`, `*out*`.

## Needs before dispatch

A reproduction against a real server process (websocket + embedded host), which the foreman feature steps cannot give. Likely home: a dispatch-level spec in isaac-cli-server that runs a hosted command which starts a turn and then blocks.
