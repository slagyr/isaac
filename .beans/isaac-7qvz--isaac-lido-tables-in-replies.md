---
# isaac-7qvz
title: 'isaac-lido: tables in replies'
status: in-progress
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-08T17:55:19Z
updated_at: 2026-12-08T17:56:01Z
---

## Why

Micah, 2026-12-08: "here's a big one, table rendering. It looks like whichever model is trying to display a list of files in a table, but it just comes out as one big block of text. Can you add table rendering to Lido?" `isaac.lido.ui.markdown` has no table support.

## Design

- GitHub-flavored pipe tables in replies: a header row, a delimiter row (`---`, `:---`, `---:`, `:---:`), then body rows. Leading/trailing pipes optional; `\|` is a literal pipe; a row with fewer cells is padded, extra cells dropped. Render `table > thead > tr > th` and `tbody > tr > td`; cell text goes through the same inline renderer (code, bold, italics, links). Alignment from the delimiter row becomes `text-align` on the cells (a class per alignment, styled in lido.css with skin variables).
- A table that doesn't parse (no delimiter row) stays text, as today. Tables inside fenced code stay code.
- Styles: compact cells with padding, hairline borders (`--line`), a subtle header background (`--code-bg`), numbers right-aligned when the delimiter says so. A wide table scrolls horizontally inside the bubble (`overflow-x: auto` wrapper), never widening the page; phone width works.
- Prototypes: add table states to the Replies page (a file list, alignment, a wide table, inline code in cells).

## Acceptance

- [ ] `isaac-lido` `features/replies.feature` "a markdown table in a reply renders as a table" passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: alignment classes; escaped pipes; ragged rows; no delimiter row stays text; a table inside a code fence stays code; inline formatting in cells.
- [ ] The prototypes' Replies page shows tables.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido c8f1fd4ec48457c691b3cb2a6fa3d70d45a447de
feature-blob: isaac-lido features/replies.feature 618bf0ca747de8b041cf79ccc20a9cdee45df653

## Landed on main (2026-12-08)

main-sha: isaac-lido f1a320bd5f62b010adb94f6a77851baeb6993a88

Implemented pipe table rendering with inline formatting, alignment, escaped pipes and ragged rows; scrollable skin-variable styling and three Replies prototype states. `bb ci` passed (144 specs, 81 features, 134 browser specs); `bb bean-gate verify isaac-7qvz` passed against the squash commit.
