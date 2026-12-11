---
# isaac-5zm9
title: 'Foreman: isaac foreman force — set an instance''s state when the record is wrong'
status: draft
type: feature
priority: normal
tags:
    - foreman
created_at: 2026-12-11T23:47:58Z
updated_at: 2026-12-11T23:47:58Z
---

Repo: **isaac-foreman** (CLI, handbook). No scenarios yet: this is a draft for Micah to shape before it is specified and baselined.

## Problem

An instance's state can only change by a transition its machine defines. When the machine was wrong, or work was finished outside it, the instance is left in a state that is not true and nothing can correct it.

Hit 2026-12-11: a machine whose workers ended every finished job in `stalled` (waiting for a human review), with no transition from there to `landed`. The reviewer merged the work by hand and closed the tasks. 47 instances were left `stalled`; the only event the machine accepted was `abandon`, so they now read `abandoned` although their work landed. The machine has since gained a `review` state and a `merged` event, but the old instances cannot be put right.

Micah, 2026-12-11: "Maybe we need a foreman command to force set the state of a machine."

## What (proposed)

- **`isaac foreman force <machine> <id> <state> [--reason <text>]`**, server-only like the rest of `foreman`, so it works through `isaac remote`.
  - Sets the instance's state to `<state>` whatever its current state is, with no transition needed.
  - Runs **no actions**: no turn is started, no alert is sent. It corrects the record; it does not do work.
  - Recorded in the instance's history as a forced change, distinguishable from a transition: `forced: <from> -> <to>  via cli`, with the reason when one is given. `foreman status` shows it.
  - Published on `isaac.foreman.bus` like a transition, so `foreman watch` and the HTTP stream see it.
  - Prints the same arrow form `foreman signal` prints.
  - Refuses: an unknown machine; an unknown instance; a state the machine does not have (exit 1, stderr names the states it does have); an instance with a turn in flight (exit 1; cancel or wait first).
- **Help:** listed in `isaac foreman --help`.
- **Handbook:** a short section after "Instances, and signaling one": when forcing is right (the record is wrong) and when it is not (to skip work: signal instead).

## Open questions for Micah

- Name: `force`, or `set-state`, or a flag on `signal`?
- Should forcing into a state with pending actions be allowed at all, given it runs none?
- Is a `foreman delete <machine> <id>` wanted too, for instances that should not be listed any more? (Today `list --state` is the only way to hide closed ones.)
- Scope: the HTTP API as well (`POST /foreman/instances/<id>/state`), or CLI only?

## Acceptance (to be completed when specified)

Scenarios in `features/foreman/force.feature`, `@wip` on isaac-foreman main and baselined before dispatch; `bb spec` and `bb features` green in isaac-foreman; `isaac foreman --help` lists the command; handbook section present.
