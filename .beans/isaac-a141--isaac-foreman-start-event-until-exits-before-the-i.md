---
# isaac-a141
title: 'isaac-foreman: start --event --until exits before the instance reaches a listed state'
status: completed
type: bug
priority: normal
created_at: 2026-12-11T17:22:13Z
updated_at: 2026-12-13T04:37:07Z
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

## Cause found (planner, 2026-12-12)

The follow never started. In `isaac.foreman.cli/run` (`src/isaac/foreman/cli.clj`, the "Shells split an unquoted EDN map" workaround) every word after `--data` (or `--set`) is joined into the data value when the first one starts with `{`. So `--data '{:title "…"}' --until landed,stalled,abandoned` became the single value `{:title "…"} --until landed,stalled,abandoned`. `edn/read-string` reads the first form and ignores the rest, `--until` is never seen, and `run-action` takes the plain branch: fire the event, return 0. That branch prints the transition and the "(turn) submitted" line itself, which is why they reached the terminal. The same command with `--until` before `--data` follows correctly. The interrupt theory above is wrong; nothing interrupted anything.

Reproduced by calling the real `run` with stubbed `start!`/`signal!`, and by the scenario below.

## Change

- Join only the words that belong to the map: from the word that starts with `{` up to the word where the braces balance (or, at the latest, stop before the next word that starts with `--`). Everything after it is parsed as options, for `--data` and `--set` alike.
- A data value with text left over after the first EDN form is an error ("--data must be one EDN map"), not silently ignored.

## Acceptance

- [ ] The scenario "options given after a --data map still count" in `features/foreman/start_and_watch.feature` passes with `@wip` removed.
- [ ] Unit specs cover: a quoted one-word map followed by options; a split map followed by options; a split map as the last argument (today's working case); `--set` with the same shapes; a map with nested braces and a string containing `--`; trailing text after the map is refused.
- [ ] Existing foreman features pass unchanged.
- [ ] `bb ci` green.

feature-baseline: isaac-foreman b52d8892b480d8145d400eb83bdb508f454f94b5
feature-blob: isaac-foreman features/foreman/start_and_watch.feature 9e67863697735620796fa9b2ddb859039c474557 35

## Implementation (2026-12-12)

Map arguments are reassembled only through their closing brace, ignoring braces inside quoted strings and preserving subsequent CLI options. `--data` and `--set` now reject a second EDN form. Removed `@wip` from the baselined scenario. Focused spec and feature pass; `bb ci` green (93 feature examples, 315 assertions); `bb bean-gate verify isaac-a141` PASS before and after squash.

## Landed on main (2026-12-12)

main-sha: isaac-foreman b3f57126576914d968fea6b76079c6cfa5fdc9b1
