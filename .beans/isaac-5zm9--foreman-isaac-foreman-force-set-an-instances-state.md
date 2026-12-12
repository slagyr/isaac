---
# isaac-5zm9
title: 'Foreman: isaac foreman force — set an instance''s state when the record is wrong'
status: completed
type: feature
priority: normal
tags:
    - foreman
created_at: 2026-12-11T23:47:58Z
updated_at: 2026-12-12T00:07:44Z
---

Repo: **isaac-foreman** (CLI, handbook). Spec: `features/foreman/force.feature` (8 `@wip` scenarios, on main).

## Problem

An instance's state can only change by a transition its machine defines. When the machine was wrong, or work was finished outside it, the instance is left in a state that is not true and nothing can correct it.

Hit 2026-12-11: a machine whose workers ended every finished job in `stalled` (waiting for a human review), with no transition from there to `landed`. The reviewer merged the work by hand and closed the tasks. 47 instances were left `stalled`; the only event the machine accepted was `abandon`, so they now read `abandoned` although their work landed. The machine has since gained a `review` state and a `merged` event, but the old instances cannot be put right.

Micah, 2026-12-11: "Maybe we need a foreman command to force set the state of a machine."

## What

- **`isaac foreman force <machine> <id> <state> [--reason <text>]`**, server-only like the rest of `foreman`, so it works through `isaac remote`.
  - Sets the instance's state to `<state>` whatever its current state is. No transition is needed.
  - Runs **no actions**: not the old state's exit, not the new state's entry, no turn, no alert. It corrects the record; it does no work.
  - Prints the arrow form `foreman signal` prints, with the event `forced`: `<id>: <from> -> <to> (forced)`, and ` - <reason>` appended when `--reason` is given.
  - Kept in the instance's history as a forced change, told apart from a transition: `foreman status` shows `forced: <from> -> <to>`, with the reason when there is one. `since` is the time of the force.
  - Published on `isaac.foreman.bus` as a transition with event `forced`, so `foreman watch` and `/foreman/stream` see it with no change of their own.
  - After a force the instance takes its new state's transitions as usual.
  - Refuses, exit 1, the instance left as it was: an unknown machine (`unknown machine: <name>`); an unknown instance (`unknown instance: <id>`); a state the machine does not have (`unknown state: <state>`, and stderr lists the states the machine has: its `:initial`, and every `:start` and `:end` of its transitions other than the wildcard).
  - Pending actions of the instance are left as they are. A turn already running for the instance is not cancelled; its event, when it comes, is judged from the new state.
- **Help:** listed in `isaac foreman --help` as `force  <machine> <id> <state>   Set an instance's state when the record is wrong`.
- **Handbook:** a short section in `resources/isaac/foreman/handbook.md` after "Instances, and signaling one": forcing is for a record that is wrong; to move work along, signal.
- **Test steps.** None new: every step in `force.feature` exists.

Out of scope (ask Micah first): an HTTP route for forcing; deleting an instance.

## Scenarios

`features/foreman/force.feature` on isaac-foreman main at `609a05b4ba477aed3d20c7308031a191362bc593`: 8 `@wip` scenarios (a state no transition leads to, and status; no actions run; the new state's transitions apply; `--reason` in output and history; a watcher sees it; unknown state refused; unknown machine or instance refused; help lists `force`).

## Acceptance

`force.feature` green with `@wip` removed; `bb spec` and full `bb features` green in isaac-foreman; `isaac foreman --help` lists `force`; the handbook has the section. Review: `force` runs no action of any kind, and writes its history entry before it reports.

feature-baseline: isaac-foreman 609a05b4ba477aed3d20c7308031a191362bc593
feature-blob: isaac-foreman features/foreman/force.feature d415cb7bf60c0befca4c7023070f519c9cd27fff


## Landed on main (2026-12-11)

main-sha: isaac-foreman 37c99ef0702ec71b185362123317fb0ab9210421

Acceptance: force.feature 8 examples / 24 assertions; bb ci green (92 feature examples / 313 assertions); bean-gate PASS on squash commit. Force writes state then forced history, publishes as transition and prints only after persistence; pending actions are retained.
