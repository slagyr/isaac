---
# isaac-qnbm
title: 'isaac-lido: slash commands (command menu and command results)'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-08T15:41:56Z
updated_at: 2026-12-08T15:59:45Z
---

## Why

Micah, 2026-12-08: "Lido needs to understand slash commands." Today a `/status` typed in Lido runs (the agent's bridge answers it), but Lido shows the answer as a crew bubble with a stuck streaming caret (it arrives as `chatter` then `turn-end`, with no `turn-start` or `reply`), and nothing tells the reader which commands exist.

## Design

**Server.**
- `GET /lido/api/sessions/:id/commands` → `{"commands": [{"name", "description"}, …]}`: `isaac.agent.slash.registry/all-commands` for that session's context (module index and the session's crew/config, as the bridge builds it), sorted by name. 404 for an unknown session. For a new session (no id yet) the page uses `GET /lido/api/commands?crew=<crew>` (same shape, context without a session).
- A message whose text is a slash command is still sent through `agent/dispatch!` as today. When the text starts with `/`, Lido hands the bridge a comm for that dispatch that publishes the command's answer as one stream event `{"type": "command", "session", "command": "<name>", "text": "<answer>", "at"}` (instead of `chatter`), then `turn-end` as usual. The name is the word after `/`. Unknown commands come back the same way, with the bridge's answer text.
- Command exchanges stay out of the transcript (the agent doesn't record them); after a reload they're gone. That's fine.

**Page.**
- Load the commands when a session opens or a new session's crew is set (`[:commands/loaded]`, value `{:commands [...]}`); keep them per session/crew.
- **Command menu**: while the composer's draft starts with `/` and has no space yet, a menu above the composer lists the commands whose name starts with what's typed after `/` (each `span.command-name` "/name" and `span.command-description`), best match first. ↑/↓ moves, Tab or Enter fills in `/name ` (a trailing space, ready for arguments), Escape closes, click picks. Enter with the menu closed sends as usual. Mobile: tap picks.
- **Command result**: a `command` event renders after the reader's `/…` message as `div.message.command`: a small `span.command-label` ("/status") and the answer in `pre.command-output` (monospace, wraps, scrolls past ~20 lines), on the panel color with a border, not as a crew bubble, no caret, no avatar. `turn-end` clears busy as usual; no thinking line or ack for commands.
- **Prototypes**: a "Slash commands" page with the menu (all commands, filtered, one match, none) and results (/status, /model with an argument, an unknown command).

## Acceptance

- [ ] `isaac-lido` `features/commands.feature`: every scenario passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: commands endpoint for a session and for `?crew=`; 404 unknown session; the command name parsed from `/name args`; a non-slash message still streams `chatter`/`reply`; menu filtering and best-first order; Tab/Enter fill `/name `.
- [ ] `bb browser-spec` covers: typing `/` opens the menu, arrows move, Enter fills, Escape closes; a `command` event renders as a command result and clears busy.
- [ ] The prototypes have the Slash commands page.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 79ec7994ad503c962695cdaf149630df4e522ade
feature-blob: isaac-lido features/commands.feature b41beed7fb742390b527c473d81c22ad726a2344

## Landed on main (2026-12-08)

main-sha: isaac-lido 0e68461c8fb5f2977dd5e665fafaa47c3e83a7e9

Implemented session/crew commands APIs, isolated command stream comm, menu interactions and result presentation, browser and JVM specs, and prototypes. `bb ci` green (137 specs, 81 features, 126 browser specs); `bb bean-gate verify isaac-qnbm --dir isaac-lido=../isaac-lido-qnbm-land` PASS on the squash commit.

## Planner note (2026-12-08): long descriptions and parameters

Micah asked whether the menu shows descriptions (it does). Prompt-template commands take theirs from their header, and some run several lines (zanebot's `/harden`). In the menu, clamp each description to two lines (full text in the row's `title`). When a command declares `:params` (prompt templates can), show them after the name in a muted style, e.g. `/review <file>`; the commands endpoint passes `params` through when present.
