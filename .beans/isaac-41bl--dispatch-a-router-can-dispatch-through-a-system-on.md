---
# isaac-41bl
title: 'Dispatch: a router can dispatch through a System One model (typed questions, no chat), chosen by the dispatcher model''s API'
status: draft
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-08T16:11:40Z
updated_at: 2026-12-08T16:11:40Z
---

## Why

Micah, 2026-12-08: a System One model could speed up dispatch, and a deployment should be able to choose how it dispatches: the chat-model dispatcher we have now, a hosted System One model, or a comparable one. Some deployments must not send prompts to a third party that has no agreement covering regulated data, so the choice has to be per router, in config.

A System One model does not write text. It takes a state and a set of typed questions and returns a choice with probabilities. Measured on skiff's own turns (77 prompts, planner-labeled):

| Dispatcher | Acceptable picks | Time per decision |
|---|---|---|
| Chat model, as logged | 30 of 50 real turns | about 1000 ms |
| System One, one choice over the candidates' descriptions plus guard questions | 75 of 77 | about 110 ms |
| Local 3–14B chat models with a JSON schema | 55 to 71 of 77 | 630 to 2260 ms |

## Design (draft, open to change)

- **Selection by the dispatcher model's API.** A router keeps `:dispatch {:dispatcher <model> :candidates …}`. When the dispatcher model's provider speaks a chat API, dispatch works as today. When it speaks the new `:system-one` API, dispatch asks questions instead. No new key on the router.
- **A `:system-one` provider API**: one call, `state` + `questions` → `answers`. The hosted service is one provider entry; anything that answers the same shape is another. It lives in its own module so the agent carries no vendor code.
- **Questions are built from config**, never from model names in code:
  - `route`: a Choice whose options are the candidate ids and whose criteria are their `:description`s.
  - `requested`: a Choice over the candidate ids plus `none`: did the user tell the assistant to use this model for this turn?
  - `needs-tools` and `go-ahead`: yes/no guards.
- **State**: the latest prompt and the last few transcript messages, clipped. (Today's dispatcher sees no transcript.)
- **Rules in code**: an explicit request wins. A candidate tagged `:no-tools` is skipped when `needs-tools` or `go-ahead` is likely. A pick below `:min-probability` falls back to the router's default. Thresholds are router config with defaults.
- **Ack**: a System One dispatcher cannot write one. With `:ack true` the ack is a fixed line naming the chosen model. Micah: "We don't need an ACK… if the ACK is only we're delegating to Model X, that's fine."
- **Logging**: `:dispatch/routed` gains the probabilities.

## Open questions

- Module name and home for the `:system-one` API and the hosted provider.
- How many transcript messages go in the state, and how they are clipped.
- Whether `:no-tools` is a tag or a model key.
- Whether the chat-model dispatcher should also get the last few messages.

## Acceptance

Written when this bean is promoted from draft, with scenarios.
