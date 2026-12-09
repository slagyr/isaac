---
# isaac-etqr
title: 'isaac-lido: code blocks and paragraphs inside list items'
status: in-progress
type: bug
priority: normal
tags:
    - lido
created_at: 2026-12-09T14:47:53Z
updated_at: 2026-12-09T16:50:36Z
---

## Why

Micah, 2026-12-09, while checking a reply in Lido: a fenced code block inside a numbered list item renders as stray backticks with the code as inline text, and the list restarts its numbering after it ("1." then "1." again). Replies from the crew often give steps with a command under each.

## Design

- Lido's markdown (`src/isaac/lido/ui/markdown.cljc`) treats a fenced block indented under a list item (by the item's content indent, 3 for `1. `, 2 for `- `) as part of that item: the item holds its paragraph(s) and a real `div.code-block` / `pre` with the copy button, as top-level code blocks do (syntax colors by the fence's language).
- The list continues across such an item: the items stay in one `ol`/`ul`, so numbering runs 1, 2, 3.
- Also inside list items: a second paragraph indented under the item, and a nested list (one level) indented under it.
- Unindented text after the list ends it, as now.

## Acceptance

- [ ] `isaac-lido` `features/replies.feature` "a code block inside a numbered list stays a code block and the list keeps counting" passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: a fenced block under `1.` and under `-`; numbering continues across it (one `ol`, three `li`); a language fence keeps its syntax colors; a second indented paragraph stays in its item; a nested list one level deep; a fence at column 0 after a list ends the list.
- [ ] The prototypes' Replies page gains a "Steps with code" section.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 2624259cad196e9b98f103f8f3ccd5fa51f861d5
feature-blob: isaac-lido features/replies.feature 7909d644b365d6c10d6125c26f5d8ed8090fe979

## Landed on main (2026-12-09)

main-sha: isaac-lido 29e19c2da8d667deda275da2d8eca53229cd17cd

Implemented list-item fences, indented paragraphs and nested lists; enabled acceptance and added the Steps with code prototype. `bb ci` green (173 browser examples, 0 failures); `bb bean-gate verify isaac-etqr` PASS on main.
