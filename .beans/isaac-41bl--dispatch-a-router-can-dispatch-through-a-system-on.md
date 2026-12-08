---
# isaac-41bl
title: 'Dispatch: every dispatcher returns a model choice and an optional ack; the prompt is configurable per dispatcher model; System One models are substitutable'
status: draft
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-08T16:11:40Z
updated_at: 2026-12-08T17:30:07Z
---

## Why

Micah, 2026-12-08: a System One model could speed up dispatch, and a deployment should be able to choose how it dispatches: a chat model, a hosted System One model, or a comparable local one. They should be substitutable. Some deployments must not send prompts to a third party that has no agreement covering regulated data, so the choice has to be per router, in config.

A System One model does not write text. It takes a state and a set of typed questions and returns a choice with probabilities. Several services and open models now speak the same wire format (`POST /v1/systemone`), including a local Ollama.

Measured on skiff's own turns (77 prompts, planner-labeled; thresholds were tuned on the hosted model):

| Dispatcher | Acceptable picks | Median time |
|---|---|---|
| Chat model with the built-in prompt, as logged | 30 of 50 real turns | about 1000 ms |
| Hosted System One model | 77 of 77 | 110 ms |
| Small chat model with a prompt written for it | 77 of 77 | 860 ms |
| Local 4B decision model via Ollama | 76 or 77 of 77 | 660 to 820 ms |
| Local 0.4B decision model via Ollama | 63 of 77 | 160 ms |

## Design (draft, open to change)

**One contract for every dispatcher.** A dispatcher returns a model choice and, optionally, an ack. Nothing else. (Micah, 2026-12-08: "if that's all that it's returning, then they should be substitutable.")

- **Chat dispatcher**: answers `{"model": "<candidate id>", "ack": "<optional line>"}`. The current `target`/`reason` shape goes away or is still read for a while (open).
- **System One dispatcher**: the choice comes from typed questions. It never writes an ack.
- **Ack**: with `:ack true`, the dispatcher's ack is used when it gave one. Otherwise the ack is built in code from the choice, a fixed line naming the model.

**The dispatcher prompt is configurable per dispatcher model.** Different chat models need different prompts. A model config may name a dispatch prompt file; when it names none, the built-in prompt is used. The prompt is a template that receives the candidates (id, description, tags), the latest prompt and the recent conversation.

- The built-in prompt wraps the conversation as data and says, after it, to route and not to answer. Without that, a chat dispatcher given conversation history answered the user's request on 20 of 50 real turns.
- Low effort is the default for a dispatcher call.

**System One selection by API.** A router keeps `:dispatch {:dispatcher <model> :candidates …}`. When the dispatcher model's provider speaks a chat API, dispatch uses the prompt. When it speaks the `:system-one` API, dispatch asks questions instead. No new key on the router.

- **A `:system-one` provider API**: one call, `state` + `questions` → `answers`. A provider entry is a base URL and a key, so the hosted service, a local Ollama and any compatible server are all config.
- **Questions are built from config**, never from model names in code: a Choice over the candidate ids with their `:description`s as criteria, a Choice for "did the user ask for this model", and yes/no guards for "needs tools" and "approves proposed work". Criteria are plain strings; some open models reject structured criteria and have small option budgets.
- **Rules in code**: an explicit request wins. A candidate tagged `:no-tools` is skipped when the guards say tools are likely. A pick below `:min-probability` falls back to the router's default. Thresholds are router config with defaults, since calibration differs by model.

**State for both kinds**: the latest prompt and the last few transcript messages, clipped. Today's dispatcher sees no transcript.

**Logging**: `:dispatch/routed` keeps model, path and elapsed time, and gains probabilities when the dispatcher gives them. `:reason` becomes optional.

## Open questions

- Where the prompt file is named: on the dispatcher model's config, or on the router's `:dispatch`.
- Keep reading the old `target`/`reason` answer shape, or cut over.
- Module name and home for the `:system-one` API.
- How many transcript messages go in the state, and how they are clipped.
- Whether `:no-tools` is a tag or a model key.
- This is probably two or three beans: the contract and configurable prompt, the conversation in the state, and the System One API.

## Acceptance

Written when this bean is promoted from draft, with scenarios.
