---
# isaac-t4nt
title: 'isaac-agent: the dispatcher keeps short prompts that need tools off the cheapest models'
status: draft
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-08T15:51:36Z
updated_at: 2026-12-08T15:51:36Z
blocked_by:
    - isaac-fzmy
---

## Why

Micah, 2026-12-08, after reviewing a day of dispatch on skiff: draft this. Two of the day's four misses sent real work to the cheapest candidate because the prompt was short:

- "Let's drop that model, remove it from the config…" was routed as "fast cheap lookups". It was live config edits plus a design question, and took 12 tool calls.
- "Give me examples with transcript history" was routed as a "simple example". It took 8 tool calls.

On held-out turns the same pattern shows: "Sounds good." after a proposed plan set off 16 tool calls, and "Approved. Land it please" set off 60. The length of a prompt says little about the work it starts.

## Design

One addition to the dispatcher's system text in `isaac.agent.bridge.dispatch` (the `SYSTEM` string):

> A prompt that needs files, commands, or a look at a running system is real work even when it is short. So is a short approval of work already proposed. Do not give either to a candidate described as for simple or short tasks.

- No model names and no new config keys. The candidate descriptions keep carrying the meaning; this sentence only tells the dispatcher how to read them.
- The JSON contract does not change.
- Handbook: one line under Dispatch, with a tip to say "no tool work" in the description of a model that should never get it.

## Proposed scenarios (not yet on module main)

For `isaac-agent` `features/bridge/dispatch.feature`, using the file's Background. Every step is already in use in that file.

```gherkin
  Scenario: the dispatcher is told that short prompts needing tools are real work
    Given the following model responses are queued:
      | type | content                                                      | model        |
      | text | {"target": {"model": "scholar"}, "reason": "edits a file"}   | quick-wire   |
      | text | Removed.                                                     | scholar-wire |
    When the user sends "Drop the old beacon from the config" on session "harbor" via memory comm
    Then LLM request 1 matches:
      | key                 | value                                                                  |
      | messages[0].content | #"(?s).*needs files, commands, or a look at a running system.*"        |
    And LLM request 2 matches:
      | key   | value        |
      | model | scholar-wire |
```

Before baselining, the planner confirms the `messages[0].content` row against the Grover wire shape for the system text.

## Acceptance

Written when this bean is promoted from draft.

## Notes

- Depends on isaac-fzmy. Same string, same feature file.
- The dispatcher sees one prompt and no transcript, so it cannot tell what "Sounds good." approves. This sentence makes it err toward the stronger model. Giving the dispatcher the last assistant message would fix it properly and is a separate decision.
