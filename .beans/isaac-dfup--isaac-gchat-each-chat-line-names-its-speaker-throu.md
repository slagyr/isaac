---
# isaac-dfup
title: 'isaac-gchat: each Chat line names its speaker through Agent''s lookup'
status: completed
type: feature
priority: normal
tags:
    - gchat
    - contacts
created_at: 2026-12-11T04:27:12Z
updated_at: 2026-12-11T16:54:36Z
parent: isaac-zt1x
blocked_by:
    - isaac-vmcp
---

Repo: **isaac-gchat**. Waits on isaac-vmcp and isaac-81g1. Part of the contacts epic (isaac-zt1x).

## Why

Chat names the speaker on every line from Google's own data (display name and email). Contacts is meant to be the one source of who is who. Ruling (Micah, 2026-12-10): Chat asks Agent's lookup for each speaker, so a line shows the contact's name when an identifier knows the handle and Google's name otherwise. Chat still depends only on Agent.

## Change

- Where a line's speaker is rendered (the triggering message, heard lines in the context block, and tool results that list messages), build the speaker's handle (`{:kind :handle :comm :gchat :id <users/…> :email … :name …}`) and pass it to `isaac.agent.api/identify`. A result with `:kind :contact` is shown by its `:name` (else `:id`); anything else keeps today's `Name <email>` rendering.
- Isaac's own lines are untouched.

## Scenario (draft)

    Scenario: a speaker an identifier knows is shown by that name on every line
      Given the party behind gchat handle "users/ada" is known as "Ada Lovelace"
      And (two Chat messages from users/ada, the second mentioning the account)
      When Google Chat delivers both message events
      Then session "gchat-spaces-ENG" has transcript matching:
        | message | user | #"(?s)\\[thread:T1\\] Ada Lovelace: the deploy is stuck.*\\[thread:T1\\] Ada Lovelace: @Isaac can you look" |

The Given is a NEW step: it registers a test identifier for one handle. Draft until Micah approves it and the scenario is on main.

feature-baseline: isaac-gchat 6fd4349f6aa0087e4b6a1ba47e4f0e4d973cd7a6
feature-blob: isaac-gchat features/comm/gchat/speakers.feature cf119da0c22206fce13ca4f98535a8773bb68c9b

## Planner note (2026-12-11)

The new Given was approved by Micah on 2026-12-10. The scenarios are on isaac-gchat main, @wip, in features/comm/gchat/speakers.feature (two scenarios; they replace the draft sketch above). The step `the party behind gchat handle "…" is known as "…"` is undefined today: implement it by registering a test identifier that answers that one handle with a contact of that name. Remove @wip when both pass.

## Landed on main (2026-12-11)

Speaker labels at dispatch and history rendering use Agent identify; persisted heard messages retain structured identity. Added a scenario-scoped test identifier. `bb ci`: 212 specs, 83 features green; `bb bean-gate verify isaac-dfup`: PASS.

main-sha: isaac-gchat 21159d0426575717ebeb39071b39d9fbbf59b84b
