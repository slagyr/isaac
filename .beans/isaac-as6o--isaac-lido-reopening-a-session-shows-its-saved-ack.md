---
# isaac-as6o
title: 'isaac-lido: reopening a session shows its saved acks'
status: in-progress
type: feature
priority: normal
tags:
    - lido
    - dispatch
created_at: 2026-12-07T01:30:21Z
updated_at: 2026-12-07T01:31:01Z
parent: isaac-yet0
---

## Why

Since isaac-o7ez, a delivered ack is saved in the session's transcript as an `ack` entry (`{:type "ack" :text … :model …}`) that the crew never reads. Lido shows acks live (isaac-vsq4) but drops them when a session is reopened, because opening a session builds its messages from user, assistant and tool entries only. Micah, 2026-12-06: acks should be saved with the session and shown, but kept from the crew.

## Design

- Bump isaac-lido's isaac-agent dependency (and isaac-agent-spec) to the release with isaac-o7ez (0.1.103, 0005129, or later).
- `GET /lido/api/sessions/:id` includes each `ack` entry in `messages`, in transcript order, as `{"role": "ack", "text": …}`. Acks count as positions for history paging (isaac-0d2u), like any other message.
- The page renders a reopened session's acks exactly as live ones (the crew's italic line in its color). A live ack and the saved copy of the same ack never show twice: after a turn ends, reloading or reopening shows one ack line for it.

## Acceptance

- [ ] `isaac-lido` `features/sessions.feature`: "reopening a session shows the acks saved with it" passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: ack entries mapped into messages; paging positions include acks.
- [ ] `bb browser-spec` covers: a reopened session renders its ack line; a live ack followed by reopening the session shows one line.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido ddf544493b8767efc47874ec0b95de9d7243d9ba
feature-blob: isaac-lido features/sessions.feature 769f6b4d54847372675957dbcc72d0a528bda23a

## Implementation notes

Pinned isaac-agent and agent-spec to release 0.1.103 (0005129). Saved acks now map to session messages before paging; the feature fixture writes an actual ack through the session store. Browser coverage checks restored italic crew lines and one line after live ack/reopen. `bb ci` green on isaac-lido; `bb bean-gate verify isaac-as6o` PASS on the squash commit.

## Landed on main (2026-12-06)

main-sha: isaac-lido 188b5e10238fe1ce7cb3d5f171848f86c3ea4a51
