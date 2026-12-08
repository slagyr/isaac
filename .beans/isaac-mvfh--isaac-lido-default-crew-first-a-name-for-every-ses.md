---
# isaac-mvfh
title: 'isaac-lido: default crew first, a name for every session, tighter sidebar'
status: in-progress
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-08T17:55:21Z
updated_at: 2026-12-08T17:56:01Z
---

## Why

Micah, 2026-12-08: "there's a lot of crew showing up that I don't really want to talk to… since Zane is my default crew, he should show up on top all the time." And: "There seems to be some extra spacing in the session list. Below where it says new session with Zane, there's a lot of white space before … the first session. Below that, there seems to be an unnamed session… I think you should always have a default session name." The unnamed one was an iMessage session whose first message is only U+FFFC (iMessage's attachment placeholder).

## Design

- **Default crew first.** `GET /lido/api/crews` puts the host's default crew first, then the rest by latest activity as now. The page puts the reader's own default (the "New sessions talk to" setting) first when set, else the host's.
- **A name for every session.** A label comes from the title, else the first user message's first line with invisible characters removed (U+FFFC, zero-width spaces/joiners, other format and control characters) and trimmed. When nothing readable is left, the label is `<Comm> session`: "iMessage session", "Discord session", "Google Chat session", "Lido session", "Cron session", "Hail session", "CLI session", "ACP session" (a known-name map, else the comm capitalized); with no comm, "Session". A Lido session with no messages yet keeps "New session".
- **Spacing.** Tighten the sidebar: the gap under the header (title, +, search) to the first crew, and between "+ New session with <crew>" and the first session, to the same small rhythm as between sessions. Check desktop and phone in the prototypes.
- **Prototypes nav.** The page list groups by `:group`; keep each group's pages together (Timestamps currently shows under a second "Conversation" heading).

## Acceptance

- [ ] `isaac-lido` `features/crews.feature` "the default crew comes first…" and `features/sessions.feature` "a session whose first message has no readable text is named after its comm" pass with `@wip` removed. The other features stay green.
- [ ] Specs cover: invisible-character stripping (U+FFFC, U+200B/C/D, U+2060, BOM); the comm-name map and fallbacks; the reader's default overriding the host's in the page order.
- [ ] `bb browser-spec` or the prototypes show the tighter spacing; the prototypes nav has one heading per group.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido c8f1fd4ec48457c691b3cb2a6fa3d70d45a447de
feature-blob: isaac-lido features/crews.feature c324c3c6889ccc0e0778fd92f7ef201df8f367a7
feature-blob: isaac-lido features/sessions.feature d20bb97e8d6bbf87af18f8bc72c26b3e13eca2de
