---
# isaac-mo8p
title: 'isaac-lido: a quieter deck: folded tool calls, configurable text, lighter theme'
status: in-progress
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-06T21:08:26Z
updated_at: 2026-12-06T22:47:39Z
---

## Why

Micah, 2026-12-06, after using the Lido deck (isaac-zbhm, 0.1.2): it looks good, but the theme is too literal and tool calls are too loud. Keep a hint of the Lido deck, not a costume. Some of the page's text should be configurable; the layout doesn't need to be.

Observations:
1. The deck theme is overdone: greeting, ship, rail line, towel lines, deck-chair footer all at once.
2. Each tool call gets its own full card, which crowds out the conversation. Tool calls are background information. OpenCode hides them until you expand them. Grok doesn't show them at all. Micah likes seeing what agents do, but most people don't.

## Proposed decisions (approved by Micah 2026-12-06: "I do want them dispatched")

1. **Tool calls fold into one quiet line per run of consecutive calls.** Example: "▸ 4 tools: read views.cljc, grep "tool-card", …". Muted color, small mono font, no card border or background, and placed in the flow of the message. Clicking expands the list. Each call in the list expands to show its result the same way it does today. While a call is running, the line shows the running call's summary and a small spinner. An error opens the group and gives that one row a coral mark. *Why:* it keeps the activity visible to Micah without making it look like conversation, and it sits between OpenCode (hidden) and Grok (gone).
2. **Tool display is a browser setting with three levels: hidden / collapsed (default) / expanded.** It's set from a small control in the header menu and remembered in localStorage, like the crew pick. *Why:* Micah wants to see everything and most people don't. This puts that choice in one place and doesn't make the layout customizable.
3. **The theme gets lighter.**
   - Keep the palette, fonts, crew colors and the time-based greeting.
   - The ship and the night stars stay only in the empty state.
   - Thinking lines go down to a few neutral ones ("<Crew> is working…", "…thinking", "…looking around"). Nautical jokes become optional text (see 4).
   - Remove the deck-chair footer.
   *Why:* one or two nautical touches carry the theme, and ten of them make it a costume.
4. **Configurable text through Lido's module config.** Config `:lido {:text {…}}` (declared in Lido's manifest so config validation accepts it). Keys: `:title`, `:greeting` (`{part-of-day}` → morning/afternoon/evening), `:empty-line` (`{crew}`), `:placeholder`, `:starters` (vector), `:thinking` (vector, `{crew}`). Each key has a default in code (pinned in the scenarios), and the page reads them from a new `GET /lido/api/settings` → `{"text": {…}}`. *Why:* the host can rename the flavor text without a fork, and it's text only, so it doesn't open up a theming system.
Items 5 and 6 (growing composer, auto-scroll) moved to their own bean: see Related.

## Scenarios

`isaac-lido` `features/quiet_deck.feature` (all `@wip`). Settings scenarios go through the HTTP host. Page scenarios use a new step seam that drives Lido's page code directly: build page state, apply actions through `isaac.lido.ui.actions/apply-action`, render with `isaac.lido.ui.views`, and match elements in the hiccup by tag and classes (`span.tok-string`) and their full text. The worker writes these steps in `feature-steps/isaac/lido/page_steps.clj`; they must be boring wrappers over the real page functions. A folded run is keyed by its first call's id (`[:tool-run/toggle <id>]`); it renders as `button.tool-run`, its calls as `li.tool-call` (`.failed` on error), and with tools hidden a `span.tool-count`.

## Acceptance

- [ ] `features/quiet_deck.feature`: all scenarios pass with `@wip` removed; the other features stay green.
- [ ] Consecutive tool calls render as one collapsed group line, and expanding it lists each call. Each call still opens its result.
- [ ] An error inside a group opens the group and marks the failed call.
- [ ] The tool display setting (hidden/collapsed/expanded) persists across reloads, and its default is collapsed.
- [ ] `:lido :text` overrides each listed string, and missing keys fall back to defaults. Covered by a scenario through `GET /lido/api/settings`.
- [ ] Deck-chair footer removed, thinking lines reduced to neutral defaults.
- [ ] Handbook updated: tool display setting, `:lido :text` keys.
- [ ] `bb ci` green on isaac-lido.

Hidden shows a small "used N tools" count (decided).

## Related

- isaac-sefp: growing composer and auto-scroll (split out)
- isaac-2k7h: color in replies

feature-baseline: isaac-lido 2129cd719be2943b81f95ed2c9bf765164fed57f
feature-blob: isaac-lido features/quiet_deck.feature ad2457e442f5e8781f40c81e71549221aab46175

## Worker checkpoint (2026-12-06)

Done: quiet_deck feature passes (7 scenarios, 25 assertions), bb ci passes (75 specs, 29 features, 59 browser specs); bean gate PASS on branch db49c39, pushed as origin/bean/isaac-mo8p. Next: landing blocked by a rebase conflict with isaac-2k7h landed at origin/main a45ce23, in feature-steps/isaac/lido/page_steps.clj (add/add) and src/isaac/lido/ui/views.cljc (content). Rebase aborted; worktree clean. Per gated landing protocol, do not resolve overlapping landed work blind; planner must authorize integration. Resume from `git rebase origin/main` in `../isaac-lido-mo8p`, inspecting conflicts at `feature-steps/isaac/lido/page_steps.clj:1` and `src/isaac/lido/ui/views.cljc:1` only after authorization.


## Landed on main (2026-12-06)

Resolved authorized overlap with isaac-2k7h: preserved markdown, syntax-highlighted tool results, model attribution and the folded tool UI. `bb ci` green (93 JVM specs, 37 features, 76 browser specs); `bb bean-gate verify isaac-mo8p --dir isaac-lido=../isaac-lido` PASS on the squash commit.

main-sha: isaac-lido dbd483ac2af9717034f6f47464cf07743b02c092
