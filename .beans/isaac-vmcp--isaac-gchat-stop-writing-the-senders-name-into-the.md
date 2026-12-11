---
# isaac-vmcp
title: 'isaac-gchat: stop writing the sender''s name into the message once agent labels it'
status: draft
type: task
priority: normal
tags:
    - gchat
    - contacts
created_at: 2026-12-11T03:59:40Z
updated_at: 2026-12-11T03:59:40Z
parent: isaac-zt1x
blocked_by:
    - isaac-k841
---

Repo: **isaac-gchat**. Waits on isaac-k841.

The Google Chat comm writes each inbound message as "Sender: text" (`canon/rendered-line`) because agent had no notion of a speaker. With isaac-k841 the crew reads every outside sender's message as `<name>: <text>` from the turn's `:from`, which this comm already supplies. The message that starts a turn must then go in as its text alone, or the crew reads the name twice. Heard-but-not-triggering lines in the context block keep their own rendering.

Deploy this together with the isaac-agent release that carries isaac-k841 on any host running Google Chat.

Draft: needs its existing scenarios rewritten `@wip` on main and a baseline.
