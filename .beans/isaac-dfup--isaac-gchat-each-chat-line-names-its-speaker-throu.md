---
# isaac-dfup
title: 'isaac-gchat: each Chat line names its speaker through Agent''s lookup'
status: draft
type: feature
priority: normal
tags:
    - gchat
    - contacts
created_at: 2026-12-11T04:27:12Z
updated_at: 2026-12-11T04:27:12Z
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
