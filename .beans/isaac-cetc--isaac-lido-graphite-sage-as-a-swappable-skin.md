---
# isaac-cetc
title: 'isaac-lido: Graphite & Sage, as a swappable skin'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-06T22:55:07Z
updated_at: 2026-12-06T23:14:04Z
---

## Why

Micah, 2026-12-06: the pool blue "is not going to fly for a long time"; he wants neutral backdrops in light and dark. Of three mockups (emailed as screenshots), he picked **Graphite & Sage**. He'd also like the colors to be customizable, "just plug in new colors": skinnable. Not built now, but the design must make it a drop-in later.

## Decisions (approved by Micah 2026-12-06: "Can we get the CETC beans started")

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

## Scenarios

`isaac-lido` `features/skin.feature` (all `@wip`). The skin is served through the existing `/lido/public/*` door. The crew-color scenario uses the page step seam from isaac-2k7h: add a `Given the page lists the sessions:` step (id, label, crew) and let `the page shows:` match a `background-color` column against the node's `:style`. `crew-color` keeps its hash (31·n + char, mod 8) and returns `var(--crew-N)`.

## Acceptance

- [ ] `features/skin.feature`: all scenarios pass with `@wip` removed; the other features stay green.
- [ ] `index.html` links the skin before `lido.css` (checked once).
- [ ] Graphite & Sage ships as the default skin, light and dark.
- [ ] `lido.css` and the page code contain no color literals (hex, rgb, hsl): a spec greps them. Inline SVG uses `currentColor` or tokens.
- [ ] Every text/background pair in the skin passes 4.5:1 in both modes (a spec computes it from the skin file).
- [ ] Crew colors and code token colors come from skin variables.
- [ ] Handbook: "Skins" section listing the tokens a skin must define.
- [ ] `bb ci` green on isaac-lido.

## Sequencing

Dispatched alongside isaac-mo8p and isaac-sefp at Micah's request; see Planner authorization for conflicts.


## Planner authorization (2026-12-06, Micah approved)

Three isaac-lido beans run at once (isaac-mo8p, isaac-sefp, isaac-cetc) and all edit views.cljc, actions.cljc, lido.css and feature-steps/isaac/lido/page_steps.clj. You may resolve rebase conflicts with any of them, or with isaac-2k7h (landed a45ce23): keep both sides' behavior, merge the step definitions into one page_steps.clj, and re-run bb ci and bb bean-gate verify before landing. This does not cover changing a baselined .feature file.

feature-baseline: isaac-lido e2c1b4f41f4e5939691aad6468bfd6cd7931f469
feature-blob: isaac-lido features/skin.feature 7c7106bb649d7d4f221259471c32e068e091edd8

## Landed on main (2026-12-06)

main-sha: isaac-lido 2d480f960df1b113cb7fcfd0b8e3d3f8e8ce9aaf

Graphite & Sage light/dark skin, CSS-only color tokens, crew-name variables,
contrast and literal-color specs, scenario steps, and handbook guidance.
`bb ci` passed (96 specs, 39 features, 76 browser examples); `bb bean-gate verify isaac-cetc` passed on the squash commit.
