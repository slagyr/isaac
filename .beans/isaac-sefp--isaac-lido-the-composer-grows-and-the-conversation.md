---
# isaac-sefp
title: 'isaac-lido: the composer grows and the conversation follows new messages'
status: draft
type: bug
tags:
    - lido
created_at: 2026-12-06T22:36:33Z
updated_at: 2026-12-06T22:36:33Z
---

## Why

Split from isaac-mo8p (Micah, 2026-12-06: "They can be separate beans"). Two bugs he hits in daily use of Lido 0.1.2, neither needing a design decision:
1. The composer doesn't grow: a long pasted multi-line message is mostly hidden.
2. Nothing scrolls: "My text disappears off the bottom, and I don't see the new bubbles appear." The page has no scroll handling at all (no match for "scroll" in src/ or lido.css).

## Design

1. **The composer grows with its content.** It grows up to about 40% of the viewport height, then scrolls inside. It shrinks back after you send. Pasting multi-line text shows all of it up to that cap. *Why:* this is what every chat client does, and the bug is that it doesn't.
2. **The conversation follows new content.** When you send, the view scrolls to your message. While a turn streams (text, tool lines, the thinking indicator), the view stays pinned to the bottom, but only if you were already within about 80 px of it. If you've scrolled up to read, it leaves you there and shows a small "↓ New messages" button that jumps back down. Opening a session starts at the bottom. *Why:* today nothing scrolls (no scroll handling in the page at all), so your message drops off the bottom and new replies show up out of sight. Following blindly would yank you away while you read back, so it only follows when you're already at the bottom.

## Ungated (proposed, pending Micah's OK)

Both behaviors live only in the browser. isaac-lido's .feature files test the server over HTTP, so no scenario could exercise this honestly. Coverage is bb browser-spec; a reviewer verifies.

## Acceptance

- [ ] The composer grows on input or paste up to about 40% of the viewport height, then scrolls inside, and resets after send (browser-spec).
- [ ] Sending scrolls to the new message; streaming keeps the view pinned to the bottom when it was within ~80 px; scrolled up, it stays put and shows "↓ New messages", which jumps to the bottom; opening a session lands at the bottom (browser-spec).
- [ ] bb ci green on isaac-lido.
