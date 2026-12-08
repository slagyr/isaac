---
# isaac-41bl
title: 'isaac-agent: a System One model can be a dispatcher (provider api :system-one, typed questions built from the candidates)'
status: draft
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-08T16:11:40Z
updated_at: 2026-12-08T17:38:43Z
blocked_by:
    - isaac-xucl
---

## Why

Micah, 2026-12-08: "We should be able to use any of these models as a dispatcher, totally substitutable for each other. Isaac should know how to handle whether it's a system one or a system two model."

A System One model does not write text. It takes a state and a set of typed questions and returns a choice with probabilities. Several services and open models speak the same wire format (`POST /v1/systemone`), including a local Ollama. Some deployments must not send prompts to a third party, so a local one matters.

isaac-xucl gives chat dispatchers the shared contract (a model and an optional ack), the conversation in the dispatcher's input, and the fallback ack. This bean makes a System One model usable in the same slot.

Measured on skiff's own turns (77 prompts, planner-labeled; thresholds tuned on the hosted model):

| Dispatcher | Acceptable picks | Median time |
|---|---|---|
| Hosted System One model | 77 of 77 | 110 ms |
| Local 4B decision model via Ollama | 76 or 77 of 77 | 660 to 820 ms |
| Small chat model with the isaac-xucl prompt | 77 of 77 | 850 ms |
| Local 0.4B decision model via Ollama | 63 of 77 | 160 ms |

## Design (draft)

- **Isaac knows the kind from the provider, not the model.** A provider entry already has `:api`. A new api, `:system-one`, marks a provider that answers typed questions. A model config says nothing new: `{:model "…" :provider :oracle}`. A router's `:dispatcher` names it like any other model.
- **The `:system-one` api**: one call, `{model, state, questions}` → `{answers}`, to `<base-url>/v1/systemone` with a bearer key when one is configured. It is not a chat api and cannot serve a turn; naming such a model as a crew's model or a candidate is a config error.
- **Questions are built from config**, with plain-string criteria:
  - `route`: a Choice over the candidate ids, criteria = their `:description`s.
  - `requested`: a Choice over the candidate ids plus `none`: did the user tell the assistant to use this model for this turn?
  - `needs-tools`, `go-ahead`: yes/no guards.
  - A router's `:guidance` (isaac-xucl) is added to the `route` instructions.
- **State**: `{conversation, latest_request}`, the same conversation isaac-xucl hands a chat dispatcher.
- **Rules in code**: `requested` other than `none` at or above `:min-probability` wins. Otherwise `route` wins if at or above `:min-probability` (default 0.4); below it the turn falls back to the crew's model, logged `:dispatch/fallback :reason :low-confidence`. A candidate tagged `:no-tools` is passed over when a guard is above 0.5.
- **Ack**: never from the model. With `:ack true` it is the isaac-xucl fallback line.
- **Logging**: `:dispatch/routed` gains `:probability`.

## Proposed scenarios (not yet on module main)

`features/bridge/dispatch_system_one.feature`, Background as in `dispatch_prompt.feature` plus a provider `oracle` with `api system-one`, a model `augur` on it, and `dispatch.dispatcher augur`.

```gherkin
  Scenario: a System One dispatcher picks the model from typed questions
    Given the following System One answers are queued:
      | question  | choice  | probability |
      | route     | scholar | 0.91        |
      | requested | none    | 0.99        |
    And the following model responses are queued:
      | type | content                   | model        |
      | text | Refactored the scheduler. | scholar-wire |
    When the user sends "Refactor the beacon scheduler" on session "harbor" via memory comm
    Then LLM request 1 matches:
      | key   | value        |
      | model | scholar-wire |
    And the System One request matches:
      | key                              | value                                  |
      | model                            | augur-1                                |
      | state.latest_request             | Refactor the beacon scheduler          |
      | questions.route.type             | choice                                 |
      | questions.route.criteria.scholar | Slow and careful, for deep coding work |
    And the log has entries matching:
      | level | event            | session | model   |
      | :info | :dispatch/routed | harbor  | scholar |

  Scenario: a model the user asks for by name wins over the route
    Given the following System One answers are queued:
      | question  | choice  | probability |
      | route     | scholar | 0.80        |
      | requested | sprint  | 0.95        |
    …
    Then LLM request 1 matches:
      | key   | value       |
      | model | sprint-wire |

  Scenario: an unsure System One dispatcher falls back to the crew's model
    Given the following System One answers are queued:
      | question  | choice  | probability |
      | route     | scholar | 0.30        |
      | requested | none    | 0.99        |
    …
    Then the log has entries matching:
      | level | event              | session | reason          |
      | :warn | :dispatch/fallback | harbor  | :low-confidence |

  Scenario: with ack on, a System One dispatcher's ack names the chosen model
    …
    Then the memory comm has events matching:
      | event    | kind         | text                     |
      | bulletin | dispatch/ack | Handing this to scholar. |
```

Step ledger:

| # | Step phrase | Kind | Repo | Status | Why needed |
|---|---|---|---|---|---|
| 1 | **the following System One answers are queued:** | Given | isaac-agent | **NEW** | A fake System One provider, as Grover is for chat. The URL stub step only covers web tools. |
| 2 | **the System One request matches:** | Then | isaac-agent | **NEW** | Read the state and questions Isaac sent. |
| 3 | the following model responses are queued: | Given | isaac-agent | reused | |
| 4 | the user sends … on session … via memory comm | When | isaac-agent | reused | |
| 5 | LLM request N matches: | Then | isaac-agent | reused | |
| 6 | the log has entries matching: | Then | foundation | reused | |
| 7 | the memory comm has events matching: | Then | isaac-agent | reused | |

Net new: 2.

## Open questions

- The two new steps above need Micah's approval.
- Home: inside isaac-agent beside the other apis, or its own module.
- `:no-tools` as a tag or a model key.

## Acceptance

Written when this bean is promoted from draft.
