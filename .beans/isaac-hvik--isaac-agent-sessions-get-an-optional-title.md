---
# isaac-hvik
title: 'isaac-agent: sessions get an optional title'
status: in-progress
type: feature
priority: normal
tags:
    - sessions
created_at: 2026-12-05T23:31:10Z
updated_at: 2026-12-05T23:32:28Z
---

## Why

Sessions have an id (their key, e.g. `discord-417`) and a `:name` that mirrors it, but no human name for the conversation. isaac-lido wants to show and set titles ("Beacon maintenance"), and the CLI and other comms (ACP's session list has a title field) can use the same thing.

Decision (2026-12-05, Micah): the title lives on the session, not in a module's private record.

## Design

- `isaac.agent.session.schema/Session` gains `:title`: an optional, operator-mutable string. Setting it never changes `:id`, `:key` or `:name`.
- `isaac sessions set <id>.title <text>` and `sessions unset <id>.title` work through the existing schema walker.
- `sessions show` (text and `--json`) includes the title when set.
- `sessions list` gains a `TITLE` column, last, blank for untitled sessions. Existing columns keep their order.
- Opening a session accepts `:title` in its opts (`isaac.agent.api/create-session!` and the `SessionStore` `open-session!`, file and memory stores), and `update-session!` can set it, so a comm can title a session in code.
- The file store's session record keeps `:title` across reload and conform.

## Acceptance

- [ ] `isaac-agent` `features/session/title.feature`: both scenarios pass with `@wip` removed. Every other feature stays green (the `sessions list` scenarios in `features/session/cli.feature` included).
- [ ] Specs cover `:title` through `open-session!` and `update-session!` on both the file and memory stores.
- [ ] `bb ci` green on isaac-agent.

feature-baseline: isaac-agent ad8435e4684fabf0a89e28cb0de8f0137de00fe7
feature-blob: isaac-agent features/session/title.feature 53f2b2378499d208c380c7557762fb11edbb971a

## Implementation (2026-12-05)

Session schema retains optional operator-mutable :title. File and memory stores accept it at open, retain updates and preserve it on reload. CLI show (text/JSON) and list (last TITLE column, blank when unset) expose it; set/unset use the existing schema walker. Specs cover both stores, schema, CLI and API. `bb ci` green: 2125 specs, 987 features, zero failures (one pre-existing pending mid-turn compaction scenario). Bean gate PASS on branch and squash commit.

## Landed on main (2026-12-05)

main-sha: isaac-agent 43e5f95590d37557deffaca32393a0d323b88298
