---
# isaac-argj
title: 'isaac-agent: the dispatcher treats model names in a prompt as subject matter, not a routing request'
status: draft
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-08T15:51:35Z
updated_at: 2026-12-08T15:51:35Z
blocked_by:
    - isaac-fzmy
---

## Why

Micah, 2026-12-08, after reviewing a day of dispatch on skiff: draft this. Of 22 routed turns, the dispatcher picked a defensible model on 18. Two of the four misses came from reading the prompt's topic as a routing request:

- "Are those two coding models worth keeping?" went to one of the models named in the question. That model was not reachable, the turn died, and the user had to ask again.
- "Why not make the fast model routable? If we're out of credits on the others…" went to a different provider, with the reason "when out of credits". The user's hypothetical was taken as fact.

The dispatcher classifies what the prompt talks about, not what it asks for. A prompt about models gets routed by the names in it.

## Design

One addition to the dispatcher's system text in `isaac.agent.bridge.dispatch` (the `SYSTEM` string), after the sentence isaac-fzmy adds:

> Model names in the prompt are subject matter, not a routing request. Pick a named model only when the user tells you to use it for this turn. Treat "if" and "what if" as questions, not as facts.

- The JSON contract does not change.
- An explicit request still works: "Use scholar for this one" routes to scholar when scholar is a candidate.
- Handbook: one line under Dispatch.

## Proposed scenarios (not yet on module main)

For `isaac-agent` `features/bridge/dispatch.feature`, using the file's Background. Every step is already in use in that file.

```gherkin
  Scenario: the dispatcher is told that model names in a prompt are subject matter
    Given the following model responses are queued:
      | type | content                                                    | model       |
      | text | {"target": {"model": "sprint"}, "reason": "an opinion"}    | quick-wire  |
      | text | Keep it.                                                   | sprint-wire |
    When the user sends "Is scholar worth keeping?" on session "harbor" via memory comm
    Then LLM request 1 matches:
      | key                 | value                                                              |
      | messages[0].content | #"(?s).*Model names in the prompt are subject matter.*"            |
    And LLM request 2 matches:
      | key   | value       |
      | model | sprint-wire |
```

Before baselining, the planner confirms the `messages[0].content` row against the Grover wire shape for the system text. No scenario in the dispatch features reads the system text today.

## Acceptance

Written when this bean is promoted from draft.

## Notes

- Depends on isaac-fzmy (slash commands skip the dispatcher; the previous model is only a hint). Both edit the same string and the same feature file.
- Related finding, not in scope here: with `:ack true` the crew's voice text shares the dispatcher's prompt, and routing reasons cite it ("fits crew voice"). Worth its own bean if it keeps showing up.
