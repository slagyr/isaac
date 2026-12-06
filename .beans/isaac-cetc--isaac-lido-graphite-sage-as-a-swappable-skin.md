---
# isaac-cetc
title: 'isaac-lido: Graphite & Sage, as a swappable skin'
status: draft
type: feature
tags:
    - lido
created_at: 2026-12-06T22:55:07Z
updated_at: 2026-12-06T22:55:07Z
---

## Why

Micah, 2026-12-06: the pool blue "is not going to fly for a long time"; he wants neutral backdrops in light and dark. Of three mockups (emailed as screenshots), he picked **Graphite & Sage**. He'd also like the colors to be customizable, "just plug in new colors": skinnable. Not built now, but the design must make it a drop-in later.

## Decisions

1. **Graphite & Sage replaces the Lido deck palette** (light and dark via `prefers-color-scheme`).

   | token | light | dark |
   |---|---|---|
   | `--bg` | `#F6F7F6` | `#141716` |
   | `--sidebar` | `#ECEEEC` | `#1A1E1C` |
   | `--panel` | `#FFFFFF` | `#212624` |
   | `--ink` | `#1B1F1D` | `#E6EBE8` |
   | `--muted` | `#626A66` | `#98A39D` |
   | `--line` | `#DDE2DF` | `#2F3633` |
   | `--accent` | `#3F7A5E` | `#7FC4A0` |
   | `--user-bubble` | `#E7EBE8` | `#2A302D` |
   | `--code-bg` | `#EEF1EF` | `#1A1E1C` |
   | `--error` | (sage-compatible red, picked to pass 4.5:1) | (same) |

2. **A skin is one CSS file of custom properties, and nothing else.** `resources/isaac/lido/public/skins/graphite-sage.css` holds every color token for both modes: surfaces, text, accent, error, the crew palette (`--crew-0` … `--crew-7`), and the code token colors (`--tok-string`, `--tok-comment`, `--tok-number`, `--tok-keyword`). `lido.css` uses only `var(--…)` and contains no color literals. `index.html` links the skin before `lido.css`.
   *Why:* swapping colors then means writing one file, with no layout or code change. The later config hook (e.g. `:lido {:skin "<classpath css>"}`) only has to change which file is linked.
3. **Crew colors come from the skin.** `crew-color` hashes a name to an index and returns `var(--crew-N)`, instead of a hex value in code.
4. **Rules carried from the mockup:** the user bubble is a tinted neutral, not solid accent; the accent appears only on links, focus rings, the crew pill and the send state; tool lines and code use `--muted` on `--code-bg`.

Not in scope: a skin picker, skin config, or any customizable layout.

## Acceptance (draft)

- [ ] Graphite & Sage ships as the default skin, light and dark.
- [ ] `lido.css` and the page code contain no color literals (hex, rgb, hsl): a spec greps them. Inline SVG uses `currentColor` or tokens.
- [ ] Every text/background pair in the skin passes 4.5:1 in both modes (a spec computes it from the skin file).
- [ ] Crew colors and code token colors come from skin variables.
- [ ] Handbook: "Skins" section listing the tokens a skin must define.
- [ ] `bb ci` green on isaac-lido.

## Sequencing

Dispatch after isaac-mo8p and isaac-2k7h land: both edit `lido.css`, and 2k7h introduces the `tok-*` classes this skin colors. Scenarios (e.g. the skin served as CSS) get written and baselined at that point.
