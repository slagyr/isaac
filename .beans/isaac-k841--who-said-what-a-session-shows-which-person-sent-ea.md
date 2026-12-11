---
# isaac-k841
title: 'isaac-agent: a message keeps its sender, and the crew is told who is speaking'
status: in-progress
type: feature
priority: high
tags:
    - lido
    - context
created_at: 2026-12-11T00:00:35Z
updated_at: 2026-12-11T04:22:27Z
parent: isaac-zt1x
---

Repo: **isaac-agent**. Part of the contacts epic (isaac-zt1x). Follow-up to isaac-vhp8 (people sign in to Lido as themselves).

## Why

Once several people talk in one session, the readers and the crew both need to know who sent each message. The turn record already says who started it (`:from`, isaac-v403) and isaac-contacts turns a handle into a named contact (isaac-o7tm). Nothing carries that to the transcript or to the crew: a stored user message has no sender, and each comm labels speakers its own way.

## Rulings (Micah, 2026-12-10)

- Contacts is what names people; this covers every comm, not just Lido.
- Both audiences: readers see who sent each message, and the crew is told who is speaking.
- Who the sender is comes with the request (for Lido, the signed-in person's verified token) and rides the turn's `:from`.

## Change

- **Stored message.** The user message a turn writes to the transcript carries `:from`: the turn record's `:from` exactly as stored (after identifiers ran, so a contact when one matched). This holds for every path that writes a turn's input as a user message: a normal turn, a parked message, and one absorbed into a running turn. `:content` stays exactly what was sent.
- **What the crew reads.** When a user message's `:from` is an outside party (`:kind :handle` or `:kind :contact`), the prompt shows its content as `<name>: <text>`, where name is `:name`, else `:id`. This applies to the message that starts the turn and to earlier messages replayed from the transcript, in every context mode agent builds itself. Other kinds (`:cli`, `:cron`, `:crew`, `:http`, `:submit`) are shown unlabelled. The label is added when the prompt is built, never stored.
- A message with no `:from` (everything written before this change) is shown as it is today.
- Handbook: the turn attribution chapter says where `:from` now also lives and how the crew sees it.

Planner's choices, open to revision: the `<name>: <text>` form (it matches what the Google Chat comm writes today), and labelling every outside sender even in a one-person session.

## Not this bean

- isaac-contacts gets one scenario proving a contact's name reaches the transcript and the crew (separate bean, waits on this).
- isaac-lido shows the sender beside each message (separate bean, waits on this and isaac-vhp8).
- The Google Chat comm writes "Sender: text" into the message itself. Once this lands it must stop, or the crew reads the name twice (separate bean; deploy the two together on a host with Google Chat).
- Context built by other modules from stored scenes (episodes) is theirs to label.

## Acceptance

- [ ] The five scenarios in `features/turn/message_sender.feature` pass with `@wip` removed.
- [ ] Unit specs cover: a parked message and an absorbed message carry `:from`; a `:contact` sender is labelled by `:name`; a message without `:from` is unlabelled; the stored `:content` never contains the label.
- [ ] Existing attribution and transcript scenarios pass unchanged.
- [ ] `bb ci` green.

feature-baseline: isaac-agent 16bed7ae264acddfba28872c91e379c8e4b25c26
feature-blob: isaac-agent features/turn/message_sender.feature 2c889101992ff79d591135d445ee290e5ab67c7f


## Landed on main (2026-12-10)

main-sha: isaac-agent 8dabb12bf19f287e333c848478d60abfce943b75

Implementation: transcript user messages retain the resolved sender on normal, held, absorbed, and continuation paths. Outside senders are labelled only in built prompts; handbook updated. bb ci: 2362 specs green, 1045 features green (1 pre-existing pending). Gate PASS on main.
