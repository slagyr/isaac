---
# isaac-yet0
title: 'Dispatch: a fast dispatcher routes every turn to the best model or crew, and acknowledges instantly'
status: draft
type: epic
priority: normal
tags:
    - dispatch
created_at: 2026-12-05T23:44:05Z
updated_at: 2026-12-05T23:44:05Z
---

## Why

Today a turn's model is fixed by config: a charge pin, then `--with-model`/cron `:with-model`, then the session's `/model`, then the crew's `:model`, then defaults. A provider that runs out is walled only after a call fails, and the turn falls back through the crew's `:model-fallback`.

Micah's idea (2026-12-05): every prompt first passes through a very fast classifier, a dispatcher, that decides how to handle it:
- which provider and model suit the task,
- which have the most usage left (from a periodically cached quota snapshot),
- whether the task is work or personal, since some providers may be used for only one of those,
- and whether another crew should handle it instead.

Like the best chat bots, it should also answer almost instantly ("On it, dispatching that"), so the person knows something is happening.

## Decisions (2026-12-05, Micah)

1. **Every turn** is dispatched, not once per episode.
2. **The dispatcher chooses the provider and model** that best handle the prompt (not just labels for code to act on).
3. **Operator rules decide what is available**: which providers and models may be used, for work and for personal tasks, and in which contexts. The dispatcher chooses only among what the rules allow.
4. **The dispatcher may delegate to another crew.** The delegate crew answers, and its answer comes back into the session being driven, which is enough context for the conversation to continue there.

## What exists to build on (isaac-agent, origin/main)

- **Seam:** `isaac.agent.bridge.core/dispatch!`, just before `isaac.agent.charge/build`. Setting the charge's `:model-ref` (or a pin) reuses the existing resolution, `apply-model-override` (alias or `provider/model`) and `make-provider`.
- **Quota:** `isaac.agent.quota/reports` returns per-provider windows (`:used-percent`, `:resets-at`, `:limited?`) and balances, cached 120 s in memory. Meters exist for `:chatgpt`, `:grok` and `:claude-code` (`<root>/cache/quota/<id>.edn`). Other providers report `:unsupported`.
- **Walls:** `provider-wall/active-wall` knows which providers just failed with usage or limit errors (memory only).
- **Fallback:** crew `:model-fallback`, `drive/fallback.clj`.
- **Subagents:** sessions have `:parent` ("Parent session id for a subagent"), a starting point for delegation.
- **Comms:** `on-bulletin` carries ship events to every comm.
- **Missing:** models and providers have no work/personal, tag, cost or description metadata. Nothing router-like exists.

## Design sketch

**Availability rules (operator config).** Models (or providers) gain `:use` (`#{:work :personal}`), `:tags` (strengths such as `:coding`, `:quick`, `:deep`) and a one-line `:description`. A crew opts in with `:dispatch {:dispatcher <fast model> :candidates [model ids] :crews [crew ids] :rules [...]}`. Rules narrow the candidates by context, for example "turns from this comm/space are work". Crews without `:dispatch` behave exactly as today. An explicit choice (pin, `--with-model`, cron `:with-model`, session `/model`) skips dispatch.

**The dispatcher call.** One call to the fast model per turn, with:
- the prompt;
- a short digest of the recent conversation;
- the eligible candidates, with their descriptions, tags, remaining usage and which one ran the previous turn;
- the delegate crews.

It answers with structured output: `{:target {:model …} | {:crew …}, :use :work|:personal, :reason "…", :ack "…"}`.

Code validates the answer. The target must be eligible under the rules, not walled and not `limited?`. When the answer is invalid, or doesn't arrive within about 3 seconds, the turn falls back to today's resolution and a warning is logged. A turn never waits on dispatch for long.

**Every-turn consequences.** Switching models between turns costs prompt-cache reuse and can break stateful providers (Claude Code keeps provider-side session state). The dispatcher is told which model ran the previous turn and should prefer continuity unless there's a reason to switch. Stateful providers need a defined rule (stay pinned within a session, or reset cleanly when switched); that gets settled in the child bean.

**Quota snapshot.** A background refresher, every few minutes, keeps a snapshot of `quota/reports` plus active walls. Dispatch only reads the snapshot, never a live meter. Unmetered providers rank after metered ones with room.

**Instant acknowledgement.** The dispatcher's `:ack` (one line, in the crew's voice) goes to the comm as a bulletin `{:kind :dispatch/ack :text …}`, after about 1.5 s unless the reply has already arrived. It is logged but kept out of the transcript the main model reads, so the crew never thinks it already answered. Each comm decides how to show it: Discord posts it (or later edits it into the reply), Lido shows a status line. A crew can turn on `:dispatch {:ack true}` without routing.

**Delegation to another crew.** The dispatcher hands the turn to a delegate crew with a short brief (what the conversation is about, plus the prompt), run in a delegate session tied to the driven session (the `:parent` link), so follow-ups to the same delegate continue its context. The delegate's answer returns into the driven session's transcript as the turn's reply, attributed to the delegate, so the front session keeps the thread.

**Visibility.** Log `:dispatch/routed` (target, use, reason, latency) and send a `:dispatch/routed` bulletin so comms can show "→ gpt-terra · work · coding" or "→ crew atticus".

## Child beans (in order; reordered 2026-12-05, Micah: routing first)

1. **isaac-yj4t** Routing: a crew's dispatcher picks each turn's model from its candidates; validation, fallback, timeout (`features/bridge/dispatch.feature`).
2. **isaac-drtb** Instant ack: the dispatcher's ack goes to the comm as a `dispatch/ack` bulletin, kept out of the transcript (`features/bridge/dispatch_ack.feature`).
3. Availability rules (`:use` work/personal, contexts), the quota-and-walls snapshot refresher, continuity and the stateful-provider rule.
4. Delegation to another crew, with the brief and the answer back into the driven session.
5. Routing and ack shown in comms (Discord, Lido).

Answer format (Micah, 2026-12-05): plain JSON text, parsed leniently, for every provider; structured output may come later where a provider has it.

## Out of scope

- Choosing a session or thread for the prompt (the "one front door" idea); dispatch works inside the session the comm already chose.
