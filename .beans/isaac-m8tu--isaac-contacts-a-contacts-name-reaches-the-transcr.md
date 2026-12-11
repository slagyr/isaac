---
# isaac-m8tu
title: 'isaac-contacts: a contact''s name reaches the transcript and the crew'
status: in-progress
type: task
priority: normal
tags:
    - contacts
created_at: 2026-12-11T03:59:39Z
updated_at: 2026-12-11T04:30:37Z
parent: isaac-zt1x
blocked_by:
    - isaac-k841
---

Repo: **isaac-contacts**. Waits on isaac-k841 (isaac-agent stores the sender on the message and labels it for the crew).

No behavior change is expected in this module: contacts already replaces a handle with the contact on the turn. This bean proves the name arrives where people and the crew read it.

## Change

- Bump the isaac-agent pins (deps.edn, bb.edn) to the commit that lands isaac-k841.
- Remove `@wip` from the scenario at the end of `features/contacts/identify.feature`.
- Handbook: one paragraph saying a contact's name is what the transcript and the crew show.

## Acceptance

- [ ] The `@wip` scenario in `features/contacts/identify.feature` passes with the tag removed.
- [ ] `bb ci` green.

feature-baseline: isaac-contacts 502b7fea3f33588e187725f903a9f3b33cb57e7c
feature-blob: isaac-contacts features/contacts/identify.feature ce722d09bdd9972a18c79c7565e0f87e7b59df46


## Landed on main (2026-12-10)

main-sha: isaac-contacts 60065233a46de6a7c4925a39ba76c359886e21b8

Removed @wip, pinned isaac-agent at isaac-k841 main commit, and documented contact name attribution. bb ci: 9 specs and 7 features green; bean-gate PASS on main.
