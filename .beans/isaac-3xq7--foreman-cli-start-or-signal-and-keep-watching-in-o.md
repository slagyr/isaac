---
# isaac-3xq7
title: 'Foreman CLI: start or signal and keep watching in one command'
status: completed
type: feature
priority: normal
created_at: 2026-12-10T20:40:07Z
updated_at: 2026-12-10T20:47:19Z
---

Repo: **isaac-foreman** (`src/isaac/foreman/cli.clj`, `resources/isaac/foreman/handbook.md`).

## Why

Sending a bean to a machine from a remote shell takes three steps today:
`foreman start`, `foreman signal … dispatch`, then `foreman watch … --until`
(isaac-2f6o). The HTTP route already births and fires in one POST. Micah's
ask (2026-12-10): one CLI command that sends the work and then stays open
with the feed.

## What to build

- `foreman start <machine> <id> --event <event>`: birth the instance (with
  `--data` as today), then fire the event, in one call. `--id` is the
  event's caller id, as on `signal`.
- `--watch` on `start` and on `signal`: after acting, stay open and follow
  that instance exactly as `foreman watch <machine> <id>` does (same
  lines, `--json` honoured).
- `--until <states>` on `start` and `signal`: the same, exiting 0 once the
  instance is in a listed state. `--until` implies watching.
- Subscribe to the bus before firing the event so no transition is
  missed. Print the birth state line once and each transition once; the
  arrow line `signal` prints and the watch's line for the same transition
  must not both appear.
- If the birth or the event fails (instance exists, no transition, bad
  data), print the usual error and exit 1 without watching. A failed
  event after a successful birth leaves the instance at its initial
  state, as two separate commands would.
- Help text and the handbook's Watching section show the one-command
  form, for example
  `isaac remote <name> -- foreman start <machine> <id> --event <event> --until <states>`.

## Acceptance

- The four scenarios in `features/foreman/start_and_watch.feature` pass
  without `@wip`.
- Unit specs cover: each transition is printed once with `--watch`;
  `--until` already satisfied by the state after the event exits at once;
  `--json` with `--watch`; `start --event` without `--watch` prints the
  birth line and the arrow line and exits 0.
- Existing `cli.feature` and `watch.feature` still pass. `bb ci` green.

feature-baseline: isaac-foreman 3fde506b980ad4add0bef11367772dffc29c48a7
feature-blob: isaac-foreman features/foreman/start_and_watch.feature ec54aa356c410f4705a482a934a18edc4cc1fb3e

## Landed on main (2026-12-10)

main-sha: isaac-foreman cb29466471da48218ab3f1ebef66e4baffb5122e

Implementation: `start --event` births and fires in one call; `--watch` and `--until` follow from a pre-event bus subscription, with JSON/text event output and no duplicated transition. The handbook documents the one-command remote form. `bb ci` passed (specs and 84 feature examples); `bb bean-gate verify isaac-3xq7 --ref isaac-foreman=cb29466471da48218ab3f1ebef66e4baffb5122e` passed.
