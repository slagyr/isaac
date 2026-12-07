---
# isaac-tx79
title: 'isaac-lido: the crew sidebar'
status: todo
type: feature
tags:
    - lido
created_at: 2026-12-07T15:44:29Z
updated_at: 2026-12-07T15:44:29Z
blocked_by:
    - isaac-89fi
---

## Why

Micah, 2026-12-07: "I like the idea of listing the crew on the left. And when you click on a crew, it expands and opens all of the sessions with that crew in order of recent activity. This way we don't need the recent section. And we would sort the crew based on which ones are most recently acted as well… We'd only want to allow one crew to be expanded at a time… the new chat… button would move to the crew. So you could spin up a [session] with any crew… We do want to have a default crew so that if I start a new session, it just automatically goes to the default." And: "50 sessions is a lot. I think we only need like five or so to open automatically. We can do search if we're looking for more, or we can have a little link that says show more."

Today the sidebar holds only the sessions Lido started or opened, so a Discord or chat session with the same crew never shows. The prototypes' "Crew sidebar" page (`bb proto`, Proposals) sketches the target look.

## Design

**Server.**
- `GET /lido/api/crews` orders `crews` by each crew's latest session `updated-at` on any comm, newest first; crews with no sessions follow alphabetically. Adds `"updated": {crew → latest updated-at}` for crews that have sessions. `default` unchanged.
- `GET /lido/api/sessions?crew=<name>` lists that crew's sessions from every comm, newest first: `limit` (default 5, at most 200; a bad value gets 400) and `"more": true|false`. Each item is the usual session view (id, crew, label, title, updated) plus `"comm"`: the origin kind (`lido`, `discord`, `cli`, …) when known.
- Without `crew`, `GET /lido/api/sessions` and search (`?q=`) behave as today.

**Page.**
- The sidebar heading says "Crew". It lists the crews in the server's order: avatar, name, how long since their latest activity, and a chevron.
- `[:crew/open crew]` opens that crew and closes any other; opening the open crew closes it. Opening loads `?crew=<name>` (5) and shows the sessions under the crew: label, then comm and relative time; the current session is highlighted and shows the spinner while busy. `[:crew-sessions/loaded]` (value `{:crew :sessions :more}`) stores them per crew.
- When `more` is true, a `button.show-more` "Show more" loads the next batch (`limit` +10) in place.
- Each open crew shows a "New session with <crew>" button: `[:session/new crew]` starts a new session with that crew (the top bar names it: `span.session-crew`). The sidebar header's "New session" is `[:session/new]`: the reader's default crew (settings), else the host's.
- The crew of the current session opens on load. Search replaces the crew list with results while it has text, as today.
- The composer's crew pill for new sessions goes: the crew comes from the button that started the session.
- After a session is created or a turn ends, refresh the crew order and the open crew's list.
- Mobile: same list in the slide-in sidebar.

**Step.** Add `the page applies the action [...] with:` (docstring EDN as the event's `:value`) to `feature-steps/isaac/lido/page_steps.clj`; it starts from a signed-in page when none exists, then renders. Approved by Micah 2026-12-07.

**Prototypes.** Replace the "Crew sidebar" sketch with the real component on the prototypes' Sidebar page (all the sketch's states, plus loading and Show more), and delete the sketch from `prototypes/proposals.cljs` / `proposals.css`.

## Acceptance

- [ ] `isaac-lido` `features/crews.feature`: every scenario passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: crew order with ties and crews without sessions; `limit` default, cap and 400; `more`; `comm` in items; one crew open at a time; `[:session/new]` falling back from the reader's default to the host's.
- [ ] `bb browser-spec` covers: clicking a crew loads and shows its sessions and closes the other; Show more loads more; a crew's New session starts a session with that crew; the current session's crew opens on load.
- [ ] The prototypes' Sidebar page shows the real crew sidebar in its states; the Proposals sketch is gone.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido f0fe9ec8ac3db12abcfe806adbc0ad928ae82a60
feature-blob: isaac-lido features/crews.feature 684208b4c335e3be9f3704bb0ccaeaf2dbc57f50
