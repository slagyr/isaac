---
# isaac-k841
title: 'Who said what: a session shows which person sent each message'
status: draft
type: feature
priority: normal
tags:
    - lido
    - context
created_at: 2026-12-11T00:00:35Z
updated_at: 2026-12-11T03:51:58Z
parent: isaac-zt1x
---

Follow-up to isaac-vhp8 (people sign in to Lido as themselves). Part of the contacts epic, isaac-zt1x.

## Why

Once several people talk in one session, the readers and the crew both need to know who sent each message. The turn record already says who started it (`:from`, isaac-v403) and isaac-contacts turns a handle into a named contact (isaac-o7tm). Nothing carries that to the transcript or to the crew: a stored user message has no sender, and each comm labels speakers its own way (Google Chat writes the name into the message text).

## Rulings (Micah, 2026-12-10)

- isaac-contacts owns this ("the context module should solve that" meant contacts).
- Both audiences: readers see who sent each message, and the crew is told who is speaking.
- Who the sender is comes with the request: for Lido, the signed-in person's verified token. Lido passes it on the turn as a handle (see the planner note on isaac-vhp8).
- It covers every comm, not just Lido: contacts names the same person wherever they arrive.

## Shape (planner's proposal, not yet ruled on)

1. **isaac-agent:** the user message a turn writes to the transcript carries the turn's `:from` as stored (the contact when one matched, else the handle). Check that a turn dispatched directly, as Lido does, has its `:from` identified like a queued turn.
2. **isaac-contacts:** tells the crew who is speaking on each turn, through a seam in isaac-agent that lets a module add a line to the turn's input. Comms then stop writing names into message text themselves (Google Chat first).
3. **isaac-lido:** shows the sender's name beside each user message, read from 1.

Each is its own bean with scenarios; this bean becomes their parent or is replaced by them.

## Open

- The wording and placement of the line the crew sees, and whether a one-person session (a DM, the CLI) shows it at all.
- Whether a sender no contact lists is shown by the name the comm gave.
