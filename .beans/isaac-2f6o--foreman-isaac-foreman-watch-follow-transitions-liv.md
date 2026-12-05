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

Done: CLI watch, nine scenarios, handbook and focused specs green, Foreman branch pushed (50b9738). Foundation background harness fix/specs pushed (af30781); full foundation features green (377 examples), full foreman specs green (111), full foreman features green (80) using foundation test-support branch via local override. Gate PASS on foreman bean branch.
Next: stock foreman `bb ci` red on two watch scenarios because pinned foundation test-support has pre-existing background thunk invocation bug; land foundation first, repin foreman to foundation main sha, rerun `bb ci` and gate. Foundation `bb ci` red on pre-existing process_memo_spec.clj:29 (expected one config load, got two), reproduced on pristine foundation main; focused test green. Resume at `isaac-foundation-isaac-2f6o/spec/isaac/foundation/config/process_memo_spec.clj:29` to get suite green or document baseline failure, then upstream landing. Do not edit frozen feature contract.
