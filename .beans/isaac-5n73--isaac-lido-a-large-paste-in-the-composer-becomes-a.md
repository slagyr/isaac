---
# isaac-5n73
title: 'isaac-lido: a large paste in the composer becomes a token, not markup in the box'
status: draft
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-14T21:19:08Z
updated_at: 2026-12-14T21:19:08Z
---

Micah pastes copied text into the Lido composer by wrapping it in triple quotes. The quotes and the block stay plain characters. Nothing marks the block off from the rest of the prompt.

The composer is a plain textarea. The draft is one string. Pasting text lands in that string. Pasting files is a separate path (isaac-m3pu) and becomes attachment chips. In the transcript, the person's messages stay plain text. Only the crew's replies are rendered as markdown.

Micah, 2026-12-14: he does not want markup inside the text area. He does not know of a chat box that renders markup while you type. For a large pasted block, Claude collapses the paste into a token instead of leaving the whole block in the box. He is wondering whether Lido should do that, rather than marking up triple quotes.

## Open

- A large paste becomes a token (a chip the person can open or remove), and the composer keeps the short prompt around it. The pasted text still goes to the crew. Triple quotes would not be required.
- Leave the box as plain text, which is what it is now.

Not settled. The lean is no markup in the textarea. The paste token is the idea to decide, not a decision.

## Out of scope

- Rendering markdown in the textarea while typing.
- Changing how crew replies are rendered.
- File paste, which already makes chips.
