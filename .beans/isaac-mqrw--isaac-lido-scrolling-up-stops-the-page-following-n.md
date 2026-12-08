---
# isaac-mqrw
title: 'isaac-lido: scrolling up stops the page following new messages'
status: completed
type: bug
priority: normal
tags:
    - lido
created_at: 2026-12-08T14:45:22Z
updated_at: 2026-12-08T14:53:05Z
---

## Why

Micah, 2026-12-08: Lido's scrolling is sticky at the bottom. Scrolling up a small amount gets undone by the next render, and it takes a big scroll to unstick. When he scrolls up, the page must stop chasing the bottom.

Cause: `:transcript/scrolled` treats the reader as pinned within 80 px of the bottom (set by isaac-sefp), so a small scroll up is re-pinned and `scroll-bottom!` snaps back. The page infers pinned-ness from position, not from the reader's intent, and its own programmatic scrolls also raise scroll events.

## Design

- Any user scroll up (wheel up, touch drag down, Page Up / Up / Home key) unpins at once, whatever the distance: new action `[:transcript/scrolled-up]`.
- The bottom zone shrinks from 80 px to 4 px. Reaching it by scrolling, or the "↓ New messages" button, re-pins.
- The page's own scroll-to-bottom must not count as the reader scrolling (no re-pin or unpin from programmatic scroll events).
- Sending a message and opening a session still pin, as before.
- Supersedes the 80 px figure in isaac-sefp. `features/following.feature`'s 60 px scenario was changed to 3 px on main so the two contracts agree (planner edit; sefp is completed).

## Scenarios

`isaac-lido` `features/scroll_intent.feature` (all `@wip`), on the page-step seam from isaac-2k7h. Wheel/touch/key wiring and programmatic-scroll filtering are browser-spec.

## Acceptance

- [ ] `features/scroll_intent.feature`: all scenarios pass with `@wip` removed; `following.feature` and the other features stay green.
- [ ] browser-spec: a 1 px wheel-up while streaming stays put and shows "↓ New messages"; a programmatic scroll-to-bottom does not unpin; scrolling back to the bottom re-pins.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 196268d9aedf9c0e5f3a53568ef167769f8b8e3d
feature-blob: isaac-lido features/scroll_intent.feature 7666d1b5ce7f9e113903c3273b6eb0727d487203


## Landed on main (2026-12-08)

Implemented wheel, touch and keyboard scroll intent; ignored programmatic scroll events and repinned within 4 px on reader return. `ISAAC_TEST_TIMEOUT_MS=180000 bb ci` green (default 60s timed out during JVM features); browser-spec 120 examples, 0 failures. `bb bean-gate verify isaac-mqrw` PASS on main.

main-sha: isaac-lido 0aef38f55669504dfea45a9f7c36db45bbdbb665
