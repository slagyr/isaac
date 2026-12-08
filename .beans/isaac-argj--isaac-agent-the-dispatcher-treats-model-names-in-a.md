---
# isaac-argj
title: 'isaac-agent: the dispatcher treats model names in a prompt as subject matter, not a routing request'
status: in-progress
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-08T15:51:35Z
updated_at: 2026-12-08T16:04:45Z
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

## Scenario

On `isaac-agent` main, tagged `@wip`, in `features/bridge/dispatch.feature`. Every step is already in use in that file.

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

The `messages[0].content` row reads the dispatcher's system message. The scenario was run on main before baselining and fails only on the missing sentence.

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch.feature`: the scenario "the dispatcher is told that model names in a prompt are subject matter" passes with `@wip` removed. The other features stay green.
- [ ] A spec covers the new sentence in the dispatcher's system text.
- [ ] The handbook's Dispatch section mentions it in one line.
- [ ] `bb ci` green on isaac-agent.

## Notes

- isaac-fzmy has landed. isaac-t4nt edits the same string and the same feature file, and is dispatched after this one lands. Leave its `@wip` scenario alone.
- Related finding, not in scope here: with `:ack true` the crew's voice text shares the dispatcher's prompt, and routing reasons cite it ("fits crew voice"). Worth its own bean if it keeps showing up.

feature-baseline: isaac-agent 43370ea887a9f415542576ba90899f477c871942
feature-blob: isaac-agent features/bridge/dispatch.feature f5de96f2b226b77162ef807b73ab555cabe23f22 158

## Implementation (2026-12-08)

Added the model-mention and hypothetical guidance to the dispatcher's SYSTEM text, a focused spec for all three instructions, and one handbook line. Removed only this bean's `@wip`; left isaac-t4nt pending. Focused spec (3 assertions) and feature (2 assertions) passed. `bb ci` passed: 2182 specs, 1013 feature examples (one pre-existing pending). First full feature run had two timing-sensitive ack scenario failures; both passed focused rerun and the full CI rerun passed. `bb bean-gate verify isaac-argj --dir isaac-agent=../isaac-agent-argj` passed on branch and `--dir isaac-agent=../isaac-agent-kleb` passed on the squash commit.

## Landed on main (2026-12-08)

main-sha: isaac-agent 1e8d173ba76992fe5571520a058e4ddb187b69a2
