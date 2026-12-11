---
# isaac-5gc9
title: 'isaac-lido: each message shows who sent it'
status: draft
type: feature
priority: normal
tags:
    - lido
    - contacts
created_at: 2026-12-11T03:59:40Z
updated_at: 2026-12-11T03:59:40Z
parent: isaac-zt1x
blocked_by:
    - isaac-k841
    - isaac-vhp8
---

Repo: **isaac-lido**. Waits on isaac-k841 (the stored user message carries `:from`) and isaac-vhp8 (people sign in as themselves).

## Change

- `GET /lido/api/sessions/:id` returns `sender` on each user message: the stored `:from`'s `:name`, else its `:id`; omitted when the message has no outside or signed-in sender.
- The page shows `span.message-sender` with that name above a user message.
- The "the page holds the messages:" step accepts a `sender` column (same phrase, one more column).

## Scenarios (draft; pushed as @wip once the two beans above land)

    Scenario: an opened session says who sent each message
      (auth on, principal "phone" with scope lido, crew cordelia on echo)
      When the client sends POST "/lido/api/sessions/lido-beacon/messages" with header "Authorization: Bearer phone-secret" and body: {"text": "Is the beacon lit?"}
      And the Lido event stream delivers a turn-end
      And the client sends GET "/lido/api/sessions/lido-beacon" with header "Authorization: Bearer phone-secret"
      Then the response JSON contains:
        | messages.0.role   | "user"  |
        | messages.0.sender | "phone" |

    Scenario: the page shows the sender above a message
      Given the page has session "lido-beacon" open with "cordelia"
      And the page holds the messages:
        | role | text               | sender       |
        | user | Is the beacon lit? | Ada Lovelace |
      When the page renders the conversation
      Then the page shows:
        | span.message-sender | Ada Lovelace |

Draft until those scenarios are on main and baselined.
