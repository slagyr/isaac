---
# isaac-5ajz
title: 'isaac-gmail: the crew reads an email under its sender once'
status: completed
type: bug
priority: normal
tags:
    - gmail
created_at: 2026-12-13T04:28:59Z
updated_at: 2026-12-13T04:34:09Z
parent: isaac-zt1x
---

Repo: **isaac-gmail**. Follows isaac-k841 / isaac-81g1 (epic isaac-zt1x, who said what).

## Why

Gmail builds the turn text as "<From header> <subject> <body>" and also passes the sender as `:from` (isaac-m8vk). Since isaac-agent 0.1.109 the crew reads an outside sender's message as "<name>: <text>", so on a current agent an email reads

    Ada Lovelace: Ada Lovelace <ada@marigold.example> Deploy window Can we ship Friday?

Gmail's own features do not show it because `deps.edn` pins an agent from before the sender label.

## Change

- Move the isaac-agent pin (and the agent-spec pins beside it) to 0.1.109 (`cce0e2a97c9158a93c757b96eb7a204613169547`) or later, so the features run against an agent that labels senders.
- The conversation turn (`start-turn!` in `src/isaac/comm/gmail/handler.clj`) passes `:names-speakers true`: the text already begins with the From line. The text and `:from` stay exactly as they are; `:authenticated` stays false.
- Leave the triage turn alone (it has no `:from`).

## Acceptance

- [ ] The scenario "the crew reads an email under its sender once" in `features/comm/gmail/gmail.feature` passes with `@wip` removed, against the moved agent pin.
- [ ] Existing Gmail features pass unchanged against the moved pin.
- [ ] `bb ci` green.

feature-baseline: isaac-gmail 5407a3807f5e5d81780fec57d1a5a5e89abbb3ac
feature-blob: isaac-gmail features/comm/gmail/gmail.feature de2fe26bf3d74b4de61a2a4f75af25817a032e38 81

## Landed on main (2026-12-13)

main-sha: isaac-gmail b7678e74b1df768ea4526d149696de2a459b5b30

Verification: `bb jvm-features features/comm/gmail/gmail.feature` (14 examples, 0 failures, 53 assertions); `bb ci` (152 specs and 51 feature examples, 0 failures); `bb bean-gate verify isaac-5ajz` PASS on the squash commit.
