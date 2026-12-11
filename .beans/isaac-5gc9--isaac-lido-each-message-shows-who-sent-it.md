---
# isaac-5gc9
title: 'isaac-lido: each message shows who sent it'
status: completed
type: feature
priority: normal
tags:
    - lido
    - contacts
created_at: 2026-12-11T03:59:40Z
updated_at: 2026-12-11T16:47:28Z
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

feature-baseline: isaac-lido b5bbb769eead4a93255e4bd9cd595f9856b7dcd5
feature-blob: isaac-lido features/message_sender.feature 967dfa28056d6946e958d18aaf24430d6a01eb91

## Planner note (2026-12-11)

Both blockers have landed. The scenarios are on isaac-lido main, @wip, in features/message_sender.feature (they replace the draft sketch above). Today the first fails with sender nil and the second finds no span.message-sender. If the stored message has no :from under Lido's current isaac-agent pin, move the pin to a commit that carries isaac-k841. Remove @wip when both pass.

## Landed on main (2026-12-11)

main-sha: isaac-lido dd7b1e498bd553512d8cffb614a31cfdf30f7348

Pinned isaac-agent to the landed isaac-k841 commit. Session API exposes the stored sender's name or id; page labels attributed user messages. `bb ci` passed (207 specs, 117 features, 190 browser specs). `bb bean-gate verify isaac-5gc9` passed against the landed main commit.
