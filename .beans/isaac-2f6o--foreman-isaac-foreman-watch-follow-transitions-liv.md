---
# isaac-2f6o
title: 'Foreman: isaac foreman watch — follow transitions live from the CLI, plus a Watching handbook section'
status: in-progress
type: feature
priority: high
tags:
    - foreman
created_at: 2026-12-05T21:23:52Z
updated_at: 2026-12-05T21:32:33Z
---

Repo: **isaac-foreman** (CLI, handbook). Spec: `features/foreman/watch.feature` (9 `@wip` scenarios, on main).

## Problem

A dispatcher that sends work to Foreman has to watch the instance so it knows when it stalls. Today the only push channel is the HTTP stream (`GET /foreman/stream`, isaac-wsm6/isaac-18wa). For an agent that is the hard path:

- It needs a second token with `foreman/read`; the `cli` token that `isaac remote` already uses gets 403 on the stream (hit 2026-12-05 by a Claude dispatcher watching a Dungeon Door quest).
- It has to parse SSE framing and heartbeat comments.
- Nothing in `isaac foreman --help` or the handbook mentions the stream, so an agent cannot discover it. The Foreman handbook chapter has no section on watching at all.

So agents fall back to polling `foreman status` once a minute.

## What

- **`isaac foreman watch <machine> [<id>]`**, server-only like the rest of `foreman`, so `isaac remote <name> -- foreman watch …` works with the existing `cli` auth. `/cli` already forwards stdout line by line over its WebSocket, so output arrives live.
  - On start it prints each live instance's current state (`<id>: <state>`), then one line per transition as it happens: `<id>: <from> -> <to> (<event>)`, with ` - <reason>` appended when the transition has one (same arrow form `foreman signal` prints).
  - Subscribes to `isaac.foreman.bus` — the same bus the HTTP stream uses. No second code path, no polling, no `store/history` reads after the snapshot.
  - `--json`: one JSON object per line, exactly the HTTP stream's event shapes (`{type:"state",…}`, `{type:"transition",…}`).
  - `--until <state>[,<state>…]`: exit 0 once the watched instance is (or reaches) one of those states. Lets an agent block without managing a process. Requires `<id>`; without it, exit 1 with usage.
  - Unknown machine: exit 1, stderr names it. Unknown instance with `<id>`: exit 1, `unknown instance`.
  - Without `--until` it runs until the client disconnects; disconnect unsubscribes (the bus already drops dead watchers).
- **Help:** listed in `isaac foreman --help` as `watch <machine> [<id>]   Follow transitions live`.
- **Handbook:** new `## Watching` section in `resources/isaac/foreman/handbook.md`, after "Instances, and signaling one". Leads with `foreman watch` (the agent recipe: dispatch, then `watch <m> <id> --until <terminal states>`), then documents the HTTP stream underneath for non-Isaac clients: URL, `foreman/read` scope, event shapes, 15 s heartbeat, how a stall arrives (a transition carrying the turn's reason).
- **Test steps.** Use the existing foundation steps `isaac is run in the background with {args}` and `the stdout eventually contains {text}` (as `logs --follow` does); after a background run, `the stdout …` steps read the background command's output, not later foreground runs'. One new step, in isaac-foreman's `feature-steps`: `the background run exits with {int}` — waits (bounded) for the background future to finish, then asserts its exit code. The foundation's `the exit code is` is shared with foreground runs, so it cannot tell the two apart.
- **Cancellation.** The foundation cancels the background future after each scenario (`future-cancel`), so `watch` must block interruptibly (e.g. a `LinkedBlockingQueue` `take`) and unsubscribe on interrupt.
- **Reason format.** ` - <reason>` (ASCII hyphen) after the arrow line.

## Scenarios

`features/foreman/watch.feature` on isaac-foreman main at `560ee69a0b979345fddc6c4753c09ef254529c90`: 9 `@wip` scenarios (state then transitions; instance filter; stall reason; `--until` on reaching and when already there; `--until` without an id; `--json` shapes; unknown machine/instance; help lists `watch`). Only the steps above are new.

## Acceptance

`watch.feature` green with `@wip` removed; `bb spec` and full `bb features` green in isaac-foreman; `isaac foreman --help` lists `watch`; handbook has the `## Watching` section covering both the CLI and the HTTP stream. Review: `watch` subscribes via `bus/subscribe!` and does not poll or re-read history after the snapshot.

feature-baseline: isaac-foreman 560ee69a0b979345fddc6c4753c09ef254529c90
feature-blob: isaac-foreman features/foreman/watch.feature e6a46627cf71c52128fe4f7ff7b64f88a235bbbd

## Work checkpoint (2026-12-05)

Done: claimed; foundation background future/output isolation committed and pushed (57bafa3); foreman CLI watch implementation, unit specs, step and @wip removal committed and pushed (88d05b1). Focused CLI spec and help scenario green.
Next: full watch.feature is red (9 failures when run with an ad hoc :watch-local override; likely classpath/source precedence issue). Run `bb features features/foreman/watch.feature` and inspect failures individually; resume at `src/isaac/foreman/cli.clj:142` and `feature-steps/isaac/foreman_steps.clj:46`. Add handbook, run foundation/foreman suites, gate, land. Foundation `bb ci` red on existing process_memo_spec.clj:29 (expected one config load, got two); assess on rebased main.
