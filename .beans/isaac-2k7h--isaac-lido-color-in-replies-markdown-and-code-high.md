---
# isaac-2k7h
title: 'isaac-lido: color in replies: markdown and code highlighting'
status: draft
type: feature
tags:
    - lido
created_at: 2026-12-06T22:36:33Z
updated_at: 2026-12-06T22:36:33Z
---

## Why

Micah, 2026-12-06: "Opencode colorizes text. How would you propose we colorize in lido?" Replies render as plain text today: no markdown, so code, lists and bold show as raw characters. OpenCode does two things: renders markdown and highlights code blocks.

## Proposed decisions (picks, pending Micah)

1. **Render markdown in replies** with a small .cljc renderer of our own, text → hiccup: headings, bold/italic, inline code, fenced code blocks, lists, links, quotes. *Why:* Scittle can't load npm packages; hiccup means no innerHTML, so reply text can never inject HTML.
2. **Light syntax highlighting in code blocks**: a small tokenizer for strings, comments, numbers, keywords and Clojure keywords, colors from theme variables so day and night both pass 4.5:1. *Why:* covers most of what OpenCode shows without vendoring highlight.js (which needs Micah's approval; revisit if this isn't enough).
3. **Highlight tool output too**: an opened read/grep result gets the same coloring; an fs__edit diff gets red/green lines; error results stay coral.
4. **Crew color stays sparing**: avatar, name and thinking dots only, never reply text. *Why:* color shows structure, not decoration; matches "tool calls are background".

## Acceptance (draft)

- [ ] Specs (plain speclj, .cljc) cover each markdown construct, nested inline formatting, unclosed fences, and that raw HTML in a reply renders as text.
- [ ] Specs cover the tokenizer for each token class and that unknown languages render uncolored.
- [ ] Opened tool results are highlighted; edit diffs show added/removed lines.
- [ ] Highlight colors meet 4.5:1 on both themes (checked once).
- [ ] Handbook mentions markdown rendering.
- [ ] bb ci green on isaac-lido.

## Open questions

- Scenarios: rendering is page-only, so this is likely ungated with browser-spec/speclj coverage, like the composer/scroll bean. Pending Micah.
