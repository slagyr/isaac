---
# isaac-mo8p
title: 'isaac-lido: a quieter deck: folded tool calls, configurable text, lighter theme, growing composer'
status: draft
type: feature
tags:
    - lido
created_at: 2026-12-06T21:08:26Z
updated_at: 2026-12-06T21:08:26Z
---

## Why

Micah, 2026-12-06, after using the Lido deck (isaac-zbhm, 0.1.2): it looks good, but the theme is too literal and tool calls are too loud. Keep a hint of the Lido deck, not a costume. Some of the page's text should be configurable; the layout doesn't need to be.

Observations:
1. The deck theme is overdone: greeting, ship, rail line, towel lines, deck-chair footer all at once.
2. Each tool call gets its own full card, which crowds out the conversation. Tool calls are background information. OpenCode hides them until you expand them. Grok doesn't show them at all. Micah likes seeing what agents do, but most people don't.
3. The composer doesn't grow: a long pasted message is mostly hidden.

## Proposed decisions (picks, pending Micah)

1. **Tool calls fold into one quiet line per run of consecutive calls.** Example: "▸ 4 tools: read views.cljc, grep "tool-card", …". Muted color, small mono font, no card border or background, and placed in the flow of the message. Clicking expands the list. Each call in the list expands to show its result the same way it does today. While a call is running, the line shows the running call's summary and a small spinner. An error opens the group and gives that one row a coral mark. *Why:* it keeps the activity visible to Micah without making it look like conversation, and it sits between OpenCode (hidden) and Grok (gone).
2. **Tool display is a browser setting with three levels: hidden / collapsed (default) / expanded.** It's set from a small control in the header menu and remembered in localStorage, like the crew pick. *Why:* Micah wants to see everything and most people don't. This puts that choice in one place and doesn't make the layout customizable.
3. **The theme gets lighter.**
   - Keep the palette, fonts, crew colors and the time-based greeting.
   - The ship and the night stars stay only in the empty state.
   - Thinking lines go down to a few neutral ones ("<Crew> is working…", "…thinking", "…looking around"). Nautical jokes become optional text (see 4).
   - Remove the deck-chair footer.
   *Why:* one or two nautical touches carry the theme, and ten of them make it a costume.
4. **Configurable text through Lido's module config.** The keys are `:lido/text`: `:title`, `:greeting` (a format with the time of day, default "Good {morning}"), `:empty-line` (with `{crew}`), `:placeholder`, `:starters` (vector), `:thinking` (vector, with `{crew}`). Each key has a default in code, and the page reads the values from a new `GET /lido/api/settings` that returns them along with the crews. *Why:* the host can rename the flavor text without a fork, and it's text only, so it doesn't open up a theming system.
5. **The composer grows with its content.** It grows up to about 40% of the viewport height, then scrolls inside. It shrinks back after you send. Pasting multi-line text shows all of it up to that cap. *Why:* this is what every chat client does, and the bug is that it doesn't.
6. **The conversation follows new content.** When you send, the view scrolls to your message. While a turn streams (text, tool lines, the thinking indicator), the view stays pinned to the bottom, but only if you were already within about 80 px of it. If you've scrolled up to read, it leaves you there and shows a small "↓ New messages" button that jumps back down. Opening a session starts at the bottom. *Why:* today nothing scrolls (no scroll handling in the page at all), so your message drops off the bottom and new replies show up out of sight. Following blindly would yank you away while you read back, so it only follows when you're already at the bottom.

## Acceptance (draft)

- [ ] Consecutive tool calls render as one collapsed group line, and expanding it lists each call. Each call still opens its result.
- [ ] An error inside a group opens the group and marks the failed call.
- [ ] The tool display setting (hidden/collapsed/expanded) persists across reloads, and its default is collapsed.
- [ ] `:lido/text` overrides each listed string, and missing keys fall back to defaults. Covered by a scenario through `GET /lido/api/settings`.
- [ ] The composer grows on input or paste up to the cap, then scrolls, and resets after send (browser-spec).
- [ ] Sending scrolls to the new message; streaming keeps the view pinned to the bottom when it was at the bottom; scrolled up, it stays put and shows "↓ New messages", which jumps to the bottom; opening a session lands at the bottom (browser-spec).
- [ ] Deck-chair footer removed, thinking lines reduced to neutral defaults.
- [ ] Handbook updated: tool display setting, `:lido/text` keys.
- [ ] `bb ci` green on isaac-lido.

## Open questions

- Should "hidden" still show a tiny "used 4 tools" hint, or nothing at all, like Grok? Pick: show the hint, so the user knows work happened.
- Should the composer-growth and auto-scroll bugs (items 5 and 6) be split out and shipped now, ahead of the design work? Pick: yes, one small bean for both. Micah is hitting both today and neither needs a design decision.
