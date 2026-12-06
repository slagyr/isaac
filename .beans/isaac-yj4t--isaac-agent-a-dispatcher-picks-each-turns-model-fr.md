---
# isaac-yj4t
title: 'isaac-agent: a dispatcher picks each turn''s model from the crew''s candidates'
status: completed
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-06T04:16:07Z
updated_at: 2026-12-06T05:11:18Z
parent: isaac-yet0
---

## Why

First slice of the dispatch epic (isaac-yet0): a crew that opts in has a fast dispatcher model pick each turn's model from a list of candidates. Routing ships first and is useful alone; operator rules, the quota snapshot and continuity come in a later slice.

Decisions (2026-12-05, Micah): dispatch every turn; the dispatcher chooses the model; routing first, before the metadata/quota slice; the dispatcher answers with plain JSON text (works with every provider, including CLI-driven ones), parsed leniently; a slow dispatcher falls back after a timeout, specified as a scenario with a new Grover step.

## Design

**Config.**
- Models gain optional `:description` (one line) and `:tags` (a set of keywords such as `:quick`, `:coding`, `:deep`).
- Crews gain optional `:dispatch {:dispatcher <model id> :candidates [<model id> …] :timeout-ms <int, default 3000>}`. Validation rejects a dispatcher or candidate that names an unknown model. Crews without `:dispatch` behave exactly as today.

**Seam.** In `isaac.agent.bridge.core/dispatch!`, before `isaac.agent.charge/build`. When the crew has `:dispatch` with candidates:
- An explicit choice skips dispatch, logged `:dispatch/skipped` with `:reason`: a session `/model` (`:session-model`), a charge pin, `--with-model` or cron `:with-model` (`:explicit-model`).
- Otherwise make one call to the dispatcher model (through the normal provider plumbing, no tools, no streaming to the comm). Its last user message holds the prompt and the candidates, one per line: id, description, tags; and which model ran the session's previous turn. The system prompt states the answer format: only a JSON object `{"target": {"model": "<candidate id>"}, "reason": "<short>"}`.
- Parse leniently: strip code fences, take the first JSON object in the text.
- A valid answer whose model is a candidate sets the charge's model (the existing `:model-ref` resolution), and the turn runs on it. Log `:dispatch/routed` with `:session`, `:model`, `:reason`, `:elapsed-ms`.
- Fallbacks, all logged `:warn :dispatch/fallback` with `:session` and `:reason`, then the turn runs on today's resolution: `:unreadable` (no JSON object, or no target model); `:ineligible` (a model outside the candidates, with `:model`); `:timeout` (no answer within `:timeout-ms`; abandon the call); `:error` (the dispatcher call failed, with the error).
- The dispatcher's call and answer never enter the session transcript; the reply is recorded with the chosen model as usual.

**New feature step** (agent session steps): `grover holds its next reply for {int} ms`. Grover waits that long before answering the next request, which still consumes its queued response; a request abandoned by a timeout must not block the next request or the scenario's teardown.

**Check while here:** a dry run suggested that after `/model scholar`, a turn sent with `… via memory comm` still ran on the crew's model, while the plain send step used `scholar`. Find out whether that is the test step or the comm path ignoring the session model; if it is the comm path, fix it (dispatch's skip rule depends on it) and note it in the bean.

**Handbook:** a "Dispatch" section in the agent chapter: opting a crew in, model descriptions and tags, how the dispatcher answers, the fallbacks and the timeout, what skips dispatch, the log events.

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch.feature`: all five scenarios pass with `@wip` removed. The full suite stays green.
- [ ] Specs cover: answer parsing (fenced, surrounded by prose, missing target, not JSON); eligibility; each skip reason; timeout and provider error fallbacks.
- [ ] `isaac config validate` rejects a `:dispatch` dispatcher or candidate naming an unknown model (spec).
- [ ] A crew without `:dispatch` makes no dispatcher call (checked once here, not as a scenario).
- [ ] The handbook has the Dispatch section.
- [ ] `bb ci` green on isaac-agent.

feature-baseline: isaac-agent f8fbabd3a4362e67bae4398b754f19d7a4bc65c7
feature-blob: isaac-agent features/bridge/dispatch.feature c46ec90bc226e4fd7809fde80765fc0c7f97c372


## Progress (2026-12-06)

Done: claimed; branch bean/isaac-yj4t @ 45e4a12 pushed. All five baselined dispatch scenarios now pass (14 assertions), including Grover timeout. The memory comm discrepancy was in its test step: channel-send-opts pinned the crew model/provider before charge/build, bypassing the session /model; removed those stale test options.
Next: expand isolated specs for skips/fallbacks and config validation, write handbook Dispatch section, run bb ci and gate. Resume at spec/isaac/agent/bridge/dispatch_spec.clj:1 and src/isaac/agent/bridge/dispatch.clj:64.


## Landed on main (2026-12-06)

main-sha: isaac-agent fc9250fa073c29a088a9210cc2ea98ebe23ef21f

Verification: bb ci green (2141 specs, 992 features; one pre-existing pending). Gate PASS on squash commit fc9250f.
