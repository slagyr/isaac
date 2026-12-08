---
# isaac-ikim
title: 'isaac-lido: a session opened mid-turn shows the crew working'
status: in-progress
type: bug
priority: normal
tags:
    - lido
created_at: 2026-12-08T14:45:22Z
updated_at: 2026-12-08T14:46:21Z
---

## Why

Micah, 2026-12-08: he refreshed Lido while a crew was working; the reopened session showed no spinner, and the reply he was waiting on appeared without any sign of work.

Cause: `:session/open` and `:session/loaded` leave `:busy?` false; only a live `turn-start` event sets it, and `GET /lido/api/sessions/:id` doesn't say whether a turn is running.

## Design

- `GET /lido/api/sessions/:id` gains `"busy": true|false`: true while a turn is in flight in that session (Isaac already tracks in-flight sessions, as `isaac sessions --in-flight` shows).
- `:session/loaded` sets `:busy?` from it, so the working indicator returns after a refresh, and again when the stream reconnects and the open session is reloaded.
- Out of scope: replaying text streamed before the refresh (it shows when the turn ends).

## Scenarios

`isaac-lido` `features/busy_on_open.feature` (all `@wip`): server (busy and idle) plus one page scenario on the page-step seam. Note the page scenario already passes on `main` only if `:busy` is honored; the worker adds it to `:session/loaded`.

## Acceptance

- [ ] `features/busy_on_open.feature`: all scenarios pass with `@wip` removed; the other features stay green.
- [ ] browser-spec: reloading mid-turn shows the working indicator; it clears at turn end.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 196268d9aedf9c0e5f3a53568ef167769f8b8e3d
feature-blob: isaac-lido features/busy_on_open.feature 520ff37af122bd759ccdc9a5bf2989394025ef0b
