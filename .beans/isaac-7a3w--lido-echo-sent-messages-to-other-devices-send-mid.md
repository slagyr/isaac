---
# isaac-7a3w
title: 'Lido: echo sent messages to other devices; send mid-turn joins the running turn'
status: draft
type: feature
priority: normal
created_at: 2026-12-19T05:21:35Z
updated_at: 2026-12-19T05:21:35Z
---

Lido request from Micah (2026-12-18). Status: draft. Design is proposed, not yet signed off; no scenarios written.

## Problem
1. Using Lido on two devices, a message sent on one never appears on the other until that device reloads the session. The event stream (`events-handler`, `src/isaac/lido/http.clj`) carries turn-start, chatter, tool-call, reply, turn-end. `message-handler` publishes nothing for the user's own message, and the sending page adds its bubble locally (`:message/send` in `ui/actions.cljc`).
2. Micah sees messages queued in Lido during a turn and wants them added to the running turn. Isaac already does this: `mid-turn-input` defaults to `:join` (`absorb-waiting!`, isaac-agent `drive/turn.clj`); no override in `~/.isaac/config`. Lido holds the draft in client-side `:queued` while `:busy?` and posts only at the next `turn-start`, so Isaac never sees it mid-turn. Unverified: what in the UI produces the queue Micah sees (the send gate reads as `(not (:busy? state))`, and the send button is disabled while busy).

## Proposed design (unapproved)
- Server: after `message-handler` accepts a send, publish `{:type "user" :session id :text :attachments :at :client <page-id>}` via `emit!`.
- Client: each page makes a random id at load and sends it with the message. A `user` event for the current session from a different id appends a user bubble; the same id ignores it (no duplicate for the sender).
- Join: sending while busy posts immediately and shows the bubble at once. No `:queued` hold. The second send must not reset `:busy?` or `:started?`. Enter always sends; stop stays separate.
- Unchanged: sessions not open on a device load full transcript on open.

## Open questions
- Does the bubble need a "joined, not yet picked up" state until the turn absorbs it?
- Does `:queued` go away entirely (clean cutover, my lean)?
- Does `:queue` mode (crew config) need to be honored by Lido?
- Reproduce the queued messages Micah sees before changing anything.

## Scenarios
None yet. Planned: two-device echo, sender not duplicated, send-while-busy reaches the running turn, attachments echo.
