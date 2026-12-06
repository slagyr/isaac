---
# isaac-mo8p
title: 'isaac-lido: a quieter deck: folded tool calls, configurable text, lighter theme'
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
Items 5 and 6 (growing composer, auto-scroll) moved to their own bean: see Related.

## Acceptance (draft)

- [ ] Consecutive tool calls render as one collapsed group line, and expanding it lists each call. Each call still opens its result.
- [ ] An error inside a group opens the group and marks the failed call.
- [ ] The tool display setting (hidden/collapsed/expanded) persists across reloads, and its default is collapsed.
- [ ] `:lido/text` overrides each listed string, and missing keys fall back to defaults. Covered by a scenario through `GET /lido/api/settings`.
- [ ] Deck-chair footer removed, thinking lines reduced to neutral defaults.
- [ ] Handbook updated: tool display setting, `:lido/text` keys.
- [ ] `bb ci` green on isaac-lido.

## Open questions

- Should "hidden" still show a tiny "used 4 tools" hint, or nothing at all, like Grok? Pick: show the hint, so the user knows work happened.

## Related

- isaac-sefp: growing composer and auto-scroll (split out)
- isaac-2k7h: color in replies
