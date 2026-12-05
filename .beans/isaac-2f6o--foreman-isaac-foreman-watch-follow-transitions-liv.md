---
# isaac-2f6o
title: 'Foreman: isaac foreman watch — follow transitions live from the CLI, plus a Watching handbook section'
status: draft
type: feature
priority: high
tags:
    - foreman
created_at: 2026-12-05T21:23:52Z
updated_at: 2026-12-05T21:23:52Z
---

Repo: **isaac-foreman** (CLI, handbook). Spec: `features/foreman/watch.feature` (new, scenarios below, `@wip` until baselined).

## Problem

A dispatcher that sends work to Foreman has to watch the instance so it knows when it stalls. Today the only push channel is the HTTP stream (`GET /foreman/stream`, isaac-wsm6/isaac-18wa). For an agent that is the hard path:

- It needs a second token with `foreman/read`; the `cli` token that `isaac remote` already uses gets 403 on the stream (hit 2026-12-05 by a Claude dispatcher watching a Dungeon Door quest).
- It has to parse SSE framing and heartbeat comments.
- Nothing in `isaac foreman --help` or the handbook mentions the stream, so an agent cannot discover it. The Foreman handbook chapter has no section on watching at all.

So agents fall back to polling `foreman status` once a minute.

## What

- **`isaac foreman watch <machine> [<id>]`**, server-only like the rest of `foreman`, so `isaac remote <name> -- foreman watch …` works with the existing `cli` auth. `/cli` already forwards stdout line by line over its WebSocket, so output arrives live.
  - On start it prints each live instance's current state (`<id>: <state>`), then one line per transition as it happens: `<id>: <from> -> <to> (<event>)`, with ` — <reason>` appended when the transition has one (same arrow form `foreman signal` prints).
  - Subscribes to `isaac.foreman.bus` — the same bus the HTTP stream uses. No second code path, no polling, no `store/history` reads after the snapshot.
  - `--json`: one JSON object per line, exactly the HTTP stream's event shapes (`{type:"state",…}`, `{type:"transition",…}`).
  - `--until <state>[,<state>…]`: exit 0 once the watched instance is (or reaches) one of those states. Lets an agent block without managing a process. Requires `<id>`; without it, exit 1 with usage.
  - Unknown machine: exit 1, stderr names it. Unknown instance with `<id>`: exit 1, `unknown instance`.
  - Without `--until` it runs until the client disconnects; disconnect unsubscribes (the bus already drops dead watchers).
- **Help:** listed in `isaac foreman --help` as `watch <machine> [<id>]   Follow transitions live`.
- **Handbook:** new `## Watching` section in `resources/isaac/foreman/handbook.md`, after "Instances, and signaling one". Leads with `foreman watch` (the agent recipe: dispatch, then `watch <m> <id> --until <terminal states>`), then documents the HTTP stream underneath for non-Isaac clients: URL, `foreman/read` scope, event shapes, 15 s heartbeat, how a stall arrives (a transition carrying the turn's reason).
- **New step (harness):** the CLI steps run a command to completion. `watch` needs a background run: `isaac is started with {cmd}` / `the started command's stdout eventually contains {text}` / `the started command exits with {n}`. Put it with the other CLI steps.

## Scenarios (draft)

```gherkin
Feature: Foreman — watch (CLI)
  `isaac foreman watch <machine> [<id>]` follows a machine's transitions
  live from the CLI: current state first, then one line per transition as
  it happens. It reads the same bus as /foreman/stream, so it needs only
  the CLI's own access.

  Background:
    (lighthouse-watch machine as in cli.feature; lamp-tending as in stream.feature for the reason scenario)

  @wip
  Scenario: watch prints current state, then each transition as it happens
    When isaac is run with "foreman start lighthouse-watch beacon-7"
    And isaac is started with "foreman watch lighthouse-watch"
    Then the started command's stdout eventually contains "beacon-7: dark"
    When isaac is run with "foreman signal lighthouse-watch beacon-7 dusk"
    Then the started command's stdout eventually contains "beacon-7: dark -> lit (dusk)"

  @wip
  Scenario: an instance id narrows the watch to that instance
    When isaac is run with "foreman start lighthouse-watch beacon-7"
    And isaac is run with "foreman start lighthouse-watch beacon-9"
    And isaac is started with "foreman watch lighthouse-watch beacon-9"
    And isaac is run with "foreman signal lighthouse-watch beacon-7 dusk"
    And isaac is run with "foreman signal lighthouse-watch beacon-9 dusk"
    Then the started command's stdout eventually contains "beacon-9: dark -> lit (dusk)"
    And the started command's stdout does not contain "beacon-7"

  @wip
  Scenario: a stall shows the turn's reason
    (lamp-tending, queued reply "event: spilled the oil is gone")
    When isaac is run with "foreman start lamp-tending beacon-7"
    And isaac is started with "foreman watch lamp-tending beacon-7"
    And isaac is run with "foreman signal lamp-tending beacon-7 dusk"
    Then the started command's stdout eventually contains "beacon-7: tending -> stranded (spilled) — the oil is gone"

  @wip
  Scenario: --until exits once the instance reaches a listed state
    When isaac is run with "foreman start lighthouse-watch beacon-7"
    And isaac is started with "foreman watch lighthouse-watch beacon-7 --until lit"
    And isaac is run with "foreman signal lighthouse-watch beacon-7 dusk"
    Then the started command exits with 0
    And the started command's stdout contains "beacon-7: dark -> lit (dusk)"

  @wip
  Scenario: --until exits at once when the instance is already there
    When isaac is run with "foreman start lighthouse-watch beacon-7"
    And isaac is run with "foreman watch lighthouse-watch beacon-7 --until dark,lit"
    Then the stdout contains "beacon-7: dark"
    And the exit code is 0

  @wip
  Scenario: --json prints the stream's event shapes
    When isaac is run with "foreman start lighthouse-watch beacon-7"
    And isaac is started with "foreman watch lighthouse-watch beacon-7 --json --until lit"
    And isaac is run with "foreman signal lighthouse-watch beacon-7 dusk --id tide-42"
    Then the started command exits with 0
    And the started command's stdout contains "{\"type\":\"state\""
    And the started command's stdout contains "\"id\":\"tide-42\""

  @wip
  Scenario: unknown machine or instance is refused
    When isaac is run with "foreman watch no-such-machine"
    Then the stderr contains "no-such-machine"
    And the exit code is 1
    When isaac is run with "foreman watch lighthouse-watch ghost-9"
    Then the stderr contains "unknown instance"
    And the exit code is 1
```

## Acceptance

`watch.feature` green with `@wip` removed; `bb spec` and full `bb features` green in isaac-foreman; `isaac foreman --help` lists `watch`; handbook has the `## Watching` section covering both the CLI and the HTTP stream. Review: `watch` subscribes via `bus/subscribe!` and does not poll or re-read history after the snapshot.

## Open (planner)

- Step names and the background-run helper are proposals; settle them against the harness's existing CLI steps before baselining.
- Baseline from isaac-foreman main `1784155cdfabd9b80ef4e5c89b3ae28c929d4466` (current at drafting).
