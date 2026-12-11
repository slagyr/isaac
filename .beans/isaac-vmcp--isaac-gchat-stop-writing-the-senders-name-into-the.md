---
# isaac-vmcp
title: 'isaac-gchat: Chat keeps its own speaker lines and tells Agent so; the stored message says who sent it'
status: completed
type: task
priority: high
tags:
    - gchat
    - contacts
created_at: 2026-12-11T03:59:40Z
updated_at: 2026-12-11T16:47:28Z
parent: isaac-zt1x
blocked_by:
    - isaac-k841
    - isaac-81g1
---

Repo: **isaac-gchat**. Waits on isaac-81g1 (isaac-agent: `:names-speakers` and `api/identify`). Part of the contacts epic (isaac-zt1x).

## Why

Since isaac-k841, Agent shows the crew every outside sender's message as `<name>: <text>`. A Chat turn's text already carries a thread marker and speaker on every line, and often a framed block of several speakers' lines. With a newer Agent and no change here, the crew would read a name in front of the "Chat context" header.

Ruling (Micah, 2026-12-10): Chat keeps its own lines and opts out of Agent's label. (Naming each speaker through Agent's lookup is isaac-gchat's next bean.)

## Change

- Bump the isaac-agent pins (deps.edn, bb.edn) to the commit that lands isaac-81g1.
- Every turn the comm dispatches carries `:names-speakers true` beside the `:from` handle it already supplies. Nothing about how lines are rendered changes.
- Handbook: one paragraph on why Chat names its own speakers.

Release note for the operator: on a host running Google Chat, this release and the isaac-agent release carrying isaac-k841 go out together.

## Acceptance

- [ ] The two `@wip` scenarios at the end of `features/comm/gchat/inbound.feature` pass with the tag removed.
- [ ] Every existing scenario passes unchanged on the new Agent pin.
- [ ] `bb ci` green.

feature-baseline: isaac-gchat 20e40599116949a328a55bf842518d8060cfb80a
feature-blob: isaac-gchat features/comm/gchat/inbound.feature ad12b1e4d7f4b625244f082644f85dc1e2911d0f

## Landed on main (2026-12-11)

Done: Agent pinned to isaac-81g1 landing in deps.edn and bb.edn; dispatch supplies :names-speakers alongside :from; handbook explains Chat framing. Both baselined scenarios enabled. `bb ci` green after rebase: 210 specs, 81 feature examples, no failures (ISAAC_TEST_TIMEOUT_MS=900000 to allow JVM startup). Gate passed on squash commit. Implementation starts at src/isaac/comm/gchat/handler.clj:251. Next: release Chat and Agent together on hosts using Google Chat.

main-sha: isaac-gchat d7afece2379a1123bdf0778829e31508af36fe83
