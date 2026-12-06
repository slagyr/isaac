---
# isaac-sefp
title: 'isaac-lido: the composer grows and the conversation follows new messages'
status: completed
type: bug
priority: normal
tags:
    - lido
created_at: 2026-12-06T22:36:33Z
updated_at: 2026-12-06T23:14:32Z
---

## Why

Split from isaac-mo8p (Micah, 2026-12-06: "They can be separate beans"). Two bugs he hits in daily use of Lido 0.1.2, neither needing a design decision:
1. The composer doesn't grow: a long pasted multi-line message is mostly hidden.
2. Nothing scrolls: "My text disappears off the bottom, and I don't see the new bubbles appear." The page has no scroll handling at all (no match for "scroll" in src/ or lido.css).

## Design

1. **The composer grows with its content.** The textarea's `rows` follows the draft's line count, from 1 up to 12, then it scrolls inside. It shrinks back after you send. Pasting multi-line text shows all of it up to that cap. *Why:* this is what every chat client does, and the bug is that it doesn't.
2. **The conversation follows new content.** When you send, the view scrolls to your message. While a turn streams (text, tool lines, the thinking indicator), the view stays pinned to the bottom, but only if you were already within about 80 px of it. If you've scrolled up to read, it leaves you there and shows a small "↓ New messages" button that jumps back down. Opening a session starts at the bottom. *Why:* today nothing scrolls (no scroll handling in the page at all), so your message drops off the bottom and new replies show up out of sight. Following blindly would yank you away while you read back, so it only follows when you're already at the bottom.

## Scenarios

`isaac-lido` `features/following.feature` (all `@wip`). Page scenarios use a new step seam that drives Lido's page code directly: build page state, apply actions through `isaac.lido.ui.actions/apply-action`, render with `isaac.lido.ui.views`, and match elements in the hiccup by tag and classes (`span.tok-string`) and their full text. The worker writes these steps in `feature-steps/isaac/lido/page_steps.clj`; they must be boring wrappers over the real page functions. Scroll position reaches page state as an action carrying the distance from the bottom; "pinned" means within 80 px. The DOM side (reading scroll position, scrolling, the textarea resizing) is covered by browser-spec.

## Acceptance

- [ ] `features/following.feature`: all scenarios pass with `@wip` removed; the other features stay green.
- [ ] browser-spec: pasting multi-line text grows the composer to the cap; streaming while pinned scrolls the real transcript element; the "↓ New messages" button scrolls it to the bottom.
- [ ] bb ci green on isaac-lido.

feature-baseline: isaac-lido 2129cd719be2943b81f95ed2c9bf765164fed57f
feature-blob: isaac-lido features/following.feature 053f992feb7440bac76746bba4316ccbff68f35b

## Work checkpoint / landing conflict (2026-12-06)

Done: `isaac-lido` `bean/isaac-sefp` @ c3ea8de is committed and pushed; `bb ci` green (61 browser examples / 153 assertions; following.feature 9 examples / 13 assertions). `bb bean-gate verify isaac-sefp` exited 0 before the rebase. No work is uncommitted.

Next: coordinate the overlapping page-step seam with newly landed isaac-2k7h (`a45ce23`) before landing. Resume at `isaac-lido/feature-steps/isaac/lido/page_steps.clj:1`: `git rebase origin/main` conflicts add/add there. Rebase was aborted, branch retained. The gated landing protocol requires a planner conflict return rather than blind rebase resolution; re-run `bb ci` and `bb bean-gate verify isaac-sefp` after the coordinated change, then land.

## Landed on main (2026-12-06)

main-sha: isaac-lido 572ce055d2bc4adbf6420879e3220eb339a09c93
