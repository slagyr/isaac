---
# isaac-0d2u
title: 'isaac-lido: open sessions at the bottom and load history as you scroll up'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-06T23:08:20Z
updated_at: 2026-12-07T00:02:53Z
---

## Why

Micah, 2026-12-06: "When you pick a conversation in Lido, it needs to scroll all the way to the bottom. In fact, I don't think we need to load the entire conversation. We probably need to load the last portion. And if I scroll up, it can do that infinite scroll where it loads more of the history." Long sessions (Zane's run to hundreds of messages) load whole and open at the top.

## Design

**Server** (`GET /lido/api/sessions/:id`).
- Returns only the latest messages: `limit` (default 50, at most 200; a bad value gets 400) counted in Lido's message list (user, assistant and tool messages as the page shows them).
- Adds `"before"`: the position in that list of the first message returned, i.e. where older messages begin; `null` when the first message of the session is included.
- `?before=<n>` returns the `limit` messages just above position `n` (positions `n-limit` … `n-1`, clipped at 0), with `"before"` set the same way. Positions don't move when new messages are added, so a cursor stays valid while the session grows. A `before` past the end is treated as the end; a negative or non-number one gets 400.
- The rest of the response (id, crew, title, …) is unchanged.

**Page.**
- Opening a session loads the latest page and scrolls to the bottom once it renders (also after reopening the same session).
- While new messages stream in, keep the view pinned to the bottom if the reader was at (or within ~80 px of) the bottom. If they had scrolled up, don't move them; show a small "↓ New messages" pill that scrolls to the bottom when clicked.
- Scrolling within ~200 px of the top loads the page before the oldest loaded message (`?before=`), shows a small loader meanwhile, and keeps the reader's place (no jump). One request at a time. When `before` is null, show a quiet "Start of the session" line at the top and stop loading.
- Respect `prefers-reduced-motion` (no smooth scrolling under it).

## Acceptance

- [ ] `isaac-lido` `features/history.feature`: both scenarios pass with `@wip` removed. The other features stay green.
- [ ] Specs cover: default limit 50; limit cap 200; bad `limit` and `before` → 400; `before` past the end; positions stable after new messages; tool messages count as positions.
- [ ] `bb browser-spec` covers: opening a session scrolls to the bottom; new messages keep the view pinned when at the bottom; scrolled up, new messages show the pill instead of moving the view; scrolling near the top loads older messages and keeps the reader's place; "Start of the session" shows when `before` is null.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido d90e774163b1ab825da8e471d7224a755b8929ac
feature-blob: isaac-lido features/history.feature 6bc9d168a36e32e9e77d5f6168556ccf27fa734a

## Landed on main (2026-12-06)

main-sha: isaac-lido b74ff8060fb0928425e0ed6356819930f8e6b20b

`bb ci` green after rebase (100 specs, 50 feature examples, 81 browser examples). `bb bean-gate verify isaac-0d2u` PASS on the squash commit.
