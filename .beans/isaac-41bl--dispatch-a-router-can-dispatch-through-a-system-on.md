---
# isaac-41bl
title: 'isaac-agent: a System One model can be a dispatcher (provider api :system-one, typed questions built from the candidates)'
status: in-progress
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-08T16:11:40Z
updated_at: 2026-12-08T18:00:27Z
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

## Design

- **The model says what kind it is.** A provider can serve both kinds, so the mark is on the model: `:api :system-one` in the model config, overriding the provider's api for that model. The provider entry keeps what it has (base URL, key). Example: `{:model "augur-1" :provider :oracle :api :system-one}`. A router's `:dispatcher` names it like any other model. (Micah, 2026-12-08: "it's really the model that's System 1 or System 2.")
- **The `:system-one` api**: one call, `{model, state, questions}` → `{answers}`, to `<provider base-url>/v1/systemone`, with the provider's bearer key when it has one. It cannot serve a turn: naming such a model as a crew's model or as a candidate is a config error.
- **Questions are built from config**, with plain-string criteria:
  - `route`: a Choice over the candidate ids, criteria = their `:description`s.
  - `requested`: a Choice over the candidate ids plus `none`: did the user tell the assistant to use this model for this turn?
  - `needs-tools`, `go-ahead`: yes/no guards.
  - A router's `:guidance` (isaac-xucl) is added to the `route` instructions.
- **State**: `{conversation, latest_request}`, the same conversation isaac-xucl hands a chat dispatcher.
- **Rules in code**: `requested` other than `none` at or above `:min-probability` wins. Otherwise `route` wins if at or above `:min-probability` (router config, default 0.4); below it the turn falls back to the crew's model, logged `:dispatch/fallback :reason :low-confidence`. A candidate tagged `:no-tools` is passed over when a guard is above 0.5.
- **Ack**: never from the model. With `:ack true` it is the isaac-xucl line, `Handing this to <model id>.`
- **Dispatch stays ephemeral.** No session, no transcript entry and no episode is written for a dispatcher call of either kind. (Micah, 2026-12-08: "for dispatching, there should be no transcript, no session.") The saved ack is the one existing exception.
- **The log is the record.** `:dispatch/routed` and `:dispatch/fallback` carry the dispatcher's answer for both kinds: `:answer` is the chat dispatcher's raw reply text (clipped to 500 characters) or the System One answers map, and `:probability` is the winning choice's probability when there is one.

## Scenarios

On `isaac-agent` main, tagged `@wip`, in `features/bridge/dispatch_system_one.feature` (four scenarios).

Two new steps, approved by Micah 2026-12-08:

| # | Step phrase | Kind | Why |
|---|---|---|---|
| 1 | `the following System One answers are queued:` | Given | A fake for the `:system-one` api, as Grover is for chat. Columns: question, choice, probability. Unlisted yes/no questions answer 0. |
| 2 | `the System One request matches:` | Then | Reads the last state and questions Isaac sent, with the usual key/value match table. |

Every other step is already in use.

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch_system_one.feature`: all four scenarios pass with `@wip` removed, using the two new steps above and no others.
- [ ] Every existing dispatch feature stays green unchanged.
- [ ] Specs cover: a model's `:api` overriding its provider's; the request body and URL for a real `:system-one` call, with and without a key; the `:no-tools` guard; `:min-probability` from config; the config error for a System One model used as a crew model or candidate; `:answer` on the log line for a chat dispatcher and for a System One dispatcher; timeout and provider errors falling back as they do today.
- [ ] The handbook's Dispatch section explains System One dispatchers, with an example model config.
- [ ] `bb ci` green on isaac-agent.

## Notes

- Runs after isaac-xucl, which adds the conversation, `:guidance` and the fallback ack this bean reuses.

## Worker checkpoint (2026-12-08)

Done: System One request/choice path, Grover simulation, two feature steps, manifest fields and role validation; four acceptance scenarios green in focused `bb features features/bridge/dispatch_system_one.feature`. Initial implementation committed as 26d8997 on bean/isaac-41bl. Next: focused specs currently red (NullPointerException in new unit examples after parsing fix); resume at `isaac-agent/spec/isaac/agent/bridge/dispatch_spec.clj:333`, repair fixture and assertions, run specs and full `bb ci`, update handbook, gate and land. No claim of green unit tests yet.

## Landed on main (2026-12-08)

main-sha: isaac-agent 3176eb313aab12abf4c1f9a5cc0217286981c91f

Verification: `bb ci` 2201 specs, 1024 feature examples (one pre-existing pending), 0 failures; `bb bean-gate verify isaac-41bl --dir isaac-agent=../isaac-agent-kleb` PASS.

feature-baseline: isaac-agent 618f24d81699b3d7c87cdd980f93cc4b436e6524
feature-blob: isaac-agent features/bridge/dispatch_system_one.feature 0a8235d187abdfd0cc5d123aaaba446c4045f19b
