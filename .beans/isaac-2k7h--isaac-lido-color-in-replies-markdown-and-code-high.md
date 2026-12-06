---
# isaac-2k7h
title: 'isaac-lido: color in replies: markdown and code highlighting'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-06T22:36:33Z
updated_at: 2026-12-06T22:51:15Z
---

## Why

Micah, 2026-12-06: "Opencode colorizes text. How would you propose we colorize in lido?" Replies render as plain text today: no markdown, so code, lists and bold show as raw characters. OpenCode does two things: renders markdown and highlights code blocks.

## Proposed decisions (approved by Micah 2026-12-06: "I do want them dispatched")

1. **Render markdown in replies** with a small .cljc renderer of our own, text → hiccup: headings, bold/italic, inline code, fenced code blocks, lists, links, quotes. *Why:* Scittle can't load npm packages; hiccup means no innerHTML, so reply text can never inject HTML.
2. **Light syntax highlighting in code blocks**: a small tokenizer for strings, comments, numbers, keywords and Clojure keywords, colors from theme variables so day and night both pass 4.5:1. *Why:* covers most of what OpenCode shows without vendoring highlight.js (which needs Micah's approval; revisit if this isn't enough).
3. **Highlight tool output too**: an opened read/grep result gets the same coloring; an fs__edit diff gets red/green lines; error results stay coral.
4. **Crew color stays sparing**: avatar, name and thinking dots only, never reply text. *Why:* color shows structure, not decoration; matches "tool calls are background".

## Scenarios

`isaac-lido` `features/replies.feature` (all `@wip`). Page scenarios use a new step seam that drives Lido's page code directly: build page state, apply actions through `isaac.lido.ui.actions/apply-action`, render with `isaac.lido.ui.views`, and match elements in the hiccup by tag and classes (`span.tok-string`) and their full text. The worker writes these steps in `feature-steps/isaac/lido/page_steps.clj`; they must be boring wrappers over the real page functions. Token classes: `tok-string`, `tok-comment`, `tok-number`, `tok-keyword` (Clojure keywords); links get `target="_blank"` and `rel="noopener"`.

## Acceptance

- [ ] `features/replies.feature`: all scenarios pass with `@wip` removed; the other features stay green.
- [ ] Specs (plain speclj, .cljc) cover each markdown construct, nested inline formatting, unclosed fences, and that raw HTML in a reply renders as text.
- [ ] Specs cover the tokenizer for each token class and that unknown languages render uncolored.
- [ ] Opened tool results are highlighted; edit diffs show added/removed lines.
- [ ] Highlight colors meet 4.5:1 on both themes (checked once).
- [ ] Handbook mentions markdown rendering.
- [ ] bb ci green on isaac-lido.


feature-baseline: isaac-lido 2129cd719be2943b81f95ed2c9bf765164fed57f
feature-blob: isaac-lido features/replies.feature 740e89daebb4fe0a8f7733c3d0a0f3e77a669850

## Landed on main (2026-12-06)

main-sha: isaac-lido a45ce234c7012f6c533fa1e0a0bf5641ec2b4771

`bb ci` green; `bb bean-gate verify isaac-2k7h --dir isaac-lido=../isaac-lido-isaac-2k7h-land` PASS.
