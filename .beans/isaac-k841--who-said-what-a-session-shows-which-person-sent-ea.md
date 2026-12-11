---
# isaac-k841
title: 'Who said what: a session shows which person sent each message'
status: draft
type: feature
tags:
    - lido
    - context
created_at: 2026-12-11T00:00:35Z
updated_at: 2026-12-11T00:00:35Z
---

Follow-up to isaac-vhp8 (people sign in to Lido as themselves).

## Why

Once several people sign in to Lido, a shared session needs to show who sent each message, to the readers and to the crew. Today a transcript user message carries no sender. The turn record does (`:from`, isaac-v403), and isaac-vhp8 fills it for Lido.

## Direction (Micah, 2026-12-10)

"I think the context module should solve that." The session's context module is where the sender gets attached to a message, not isaac-lido and not a one-off field in the transcript writer.

## Open

- Which behavior the context module owns: stamping the sender on the stored message, telling the crew who is speaking in the prompt, or both.
- How Lido reads the sender back when it opens a session.

Draft until those are settled with Micah and scenarios exist.
