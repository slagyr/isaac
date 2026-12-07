---
# isaac-3324
title: 'isaac-lido: tool calls as cards, copy buttons on code, no tool setting'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-07T16:01:53Z
updated_at: 2026-12-07T16:08:09Z
---

## Why

Micah, 2026-12-07, after comparing three looks on the prototypes' Tool calls page (`bb proto`): "I think I like the card look the best. I'd want to make sure that each one of those tool calls is expandable and collapsible… I like the summary of the tools. And then if I expand it, I get the list of cards and then I can expand and collapse cards as I want. And to be honest, I don't think we need a settings for how the tools should be displayed." And: "any code block, it would be nice if we had a tiny clipboard in the top right of the code block so we can copy it to the clipboard."

Today an opened run's rows have no side padding and inherit the page's 2.75rem button height, so they sit far apart.

## Design

**Tool cards** (the "card" candidate in `prototypes/looks.css`, moved into `lido.css` with skin variables only).
- The folded summary line stays as is (`▸ 4 tools: read …, grep …, …`), with a little padding and a hover background.
- Opened, the run is one bordered, rounded card on the panel color; each call is a row in it, split by hairlines: summary on the left, ✓/✗/spinner on the right, padded, no 2.75rem minimum.
- Each row opens and closes on its own (`[:tool/toggle id]`, as today); an open row shows its result in a code panel below it (max-height 16rem, scrolls). A failed call still opens its run and its row.
- **No tool setting.** Drop hidden/expanded: remove `:tool-display` from state, actions, views, the settings sheet and the `lido_settings` cookie (ignore it in old cookies). The settings sheet keeps only "New sessions talk to". Remove the `the page's tool display is` step if nothing uses it.

**Copy buttons.**
- Every fenced code block in a reply sits in a `div.code-block` holding a small `button.copy-code` in its top-right corner and the `pre` (the button is outside the `pre`, so the code's text is unchanged). The button shows a clipboard icon with "Copy" as visually hidden text (`aria-label "Copy code"`).
- An open tool row's result has the same button in its panel's top-right.
- Clicking copies the code's plain text (`navigator.clipboard.writeText`) and shows a check for ~1.5s; the button is visible on hover and focus on desktop, always on touch screens.

**Prototypes.** On the Tool calls page drop the "Setting: hidden/expanded" sections and the three candidate sections (and `prototypes/looks.css` with its link); the remaining sections now show the card look. Add a "Copy button" state to Replies. Keep `prototypes/scratch.css` empty.

## Acceptance

- [ ] `isaac-lido` `features/quiet_page.feature`, `features/replies.feature` and `features/user_menu.feature`: every scenario passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: an old cookie holding `tool-display` still loads; the copy button's text comes from the code, not the highlighted markup.
- [ ] `bb browser-spec` covers: clicking a row toggles its result; clicking Copy writes the code to the clipboard and shows the check.
- [ ] One-time check: `grep -rn 'tool-display' src resources` finds nothing.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 9d2132d3532992bdd42ce1e68e4b8bcaf8563dbc
feature-blob: isaac-lido features/quiet_page.feature 52ac5126c449fb14dab2f4aa235302d4d357f14c
feature-blob: isaac-lido features/replies.feature d79145b480ef04bcf1a698d7fe2987affc1e9385

## Landed on main (2026-12-07)

main-sha: isaac-lido 2fc2c4e565df4f42e02bbd2b7d6a272757e74d94

Implemented card styling, per-row expandable copyable result, copyable highlighted reply code, crew-only settings and prototype cleanup. `bb ci` passed: 120 specs, 60 feature examples, 106 browser examples. `grep -rn 'tool-display' src resources` returned no matches. Bean gate passed on the landed squash commit.
