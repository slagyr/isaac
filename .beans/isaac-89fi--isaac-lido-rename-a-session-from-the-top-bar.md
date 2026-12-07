---
# isaac-89fi
title: 'isaac-lido: rename a session from the top bar'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-07T15:26:15Z
updated_at: 2026-12-07T16:02:48Z
blocked_by:
    - isaac-y1qw
---

## Why

Micah, 2026-12-07: "I started this session a long time ago and the first thing I typed is hello. And now the name of the session is hello… I want to be able to rename it." And: "let's just make them renameable by the user for now. You can pick a default name based on the initial prompt… But then just leave them with no automatic naming after that on the back end."

## Design

**Server.** `POST /lido/api/sessions/:id/title` with `{"title": "…"}` sets the session's `:title` (trimmed) and answers 200 with the session view (id, crew, label, title). An empty or blank title removes `:title`, so the label falls back to the first message. Unknown session → 404; a body without a string `title` → 400. No automatic naming anywhere; the default label stays the first message (as today).

**Page.** In an open session the top bar shows the session's label (`span.session-label`) next to its crew. Clicking it (or Enter/Space when focused) turns it into a text input holding the current title; Enter or blur saves, Escape cancels. On save the top bar and the sidebar row update without a reload. While a session is new (no id yet) the label isn't editable.

## Acceptance

- [ ] `isaac-lido` `features/renaming.feature`: both scenarios pass with `@wip` removed. The other features stay green.
- [ ] Specs cover: title trimmed; blank clears; 404 unknown session; 400 bad body.
- [ ] `bb browser-spec` covers: click to edit, Enter saves, Escape cancels, blur saves; the sidebar row shows the new name.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido db28325dc809964c61d907d22ae9bed655c2a031
feature-blob: isaac-lido features/renaming.feature db7d048df84a050d155c703ccd1494e0fcef56b6

## Landed on main (2026-12-07)

main-sha: isaac-lido c2dad25f8fb8fdd627c427ed345289694c0041a0

Implemented authenticated title endpoint and editable top-bar label with immediate sidebar updates. Verified `ISAAC_TEST_TIMEOUT_MS=240000 bb ci` (green), focused renaming feature (2 scenarios, 5 assertions), browser specs (104 examples, 0 failures), and `bb bean-gate verify isaac-89fi` (PASS on landed main).
