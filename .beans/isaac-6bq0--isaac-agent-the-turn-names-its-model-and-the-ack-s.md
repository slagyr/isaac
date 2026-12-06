---
# isaac-6bq0
title: 'isaac-agent: the turn names its model, and the ack speaks to the request'
status: completed
type: feature
priority: high
tags:
    - dispatch
created_at: 2026-12-06T22:40:24Z
updated_at: 2026-12-06T22:54:16Z
parent: isaac-yet0
---

## Why

Two things from the first live dispatches (2026-12-06):

1. The ack talks about the routing instead of the request: "Switching to Opus for the deep build." It should sound like the crew picking up the request ("On it, digging into the dispatch scenarios.").
2. Micah wants to see which model handled each turn: "Having visibility on which agent or which model handled the request is useful. It should be in the response somewhere, even if the UI doesn't show it." Today a comm learns nothing about the model; only the log has `:dispatch/routed`.

Also seen: the dispatcher is told the previous turn's model by its provider string ("claude-opus-5-5") while candidates are listed by model id ("micah-opus"), so it guessed they were related ("its direct successor").

Decisions (2026-12-06, Micah): fix the ack's voice; put the handling model (and the dispatcher's reason) in the turn's result so every comm can carry it.

## Design

**The turn's result** (what `on-turn-end` receives) gains:
- `:model`: the id of the configured model that produced the turn's final answer (the routed model, the crew's model, a session `/model`, or the fallback model if `:model-fallback` took over).
- `:dispatch`, only when the dispatcher ran for this turn: `{:model <id> :reason <text>}` when it routed, or `{:fallback <reason keyword>}` (`:unreadable`, `:ineligible`, `:timeout`, `:error`) when it fell back. Absent when dispatch was skipped or not configured.

**The ack's voice.** The dispatcher's instruction for `"ack"` asks for one short line, in the crew's voice, acknowledging what the user asked and what the crew is about to do. It must not mention models, routing, switching or the dispatcher. (Keep it in `SYSTEM`; no new config.)

**Previous turn's model.** The dispatcher prompt's "Previous turn model" names the model id (the `:model` recorded for the session's last turn), not the provider string. Where only the provider string is known (older transcripts), map it back to the model id whose `:model` string matches, when exactly one does; otherwise say "unknown".

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch.feature`: "the turn's result names the model that handled it and why" and "a turn the dispatcher didn't route still names its model" pass with `@wip` removed. The full suite stays green.
- [ ] Specs cover: `:model` on the result for a crew-model turn, a session `/model` turn and a `:model-fallback` turn; `:dispatch` for each fallback reason; no `:dispatch` when skipped; the ack instruction forbids talk of models and routing (assert the instruction text); the previous-model line uses the id, including the provider-string mapping and the "unknown" case.
- [ ] The handbook's Dispatch section mentions `:model` and `:dispatch` on the turn result.
- [ ] `bb ci` green on isaac-agent.

feature-baseline: isaac-agent 24883ce7997882697d19367e55de268da6d5eaa5
feature-blob: isaac-agent features/bridge/dispatch.feature 18e4b672f7ba100ea3af445b355714f3b545b17b

## Landed on main (2026-12-06)

The turn result reports the configured handling model id and the routing decision; the ack prompt stays in the crew's voice and prior-turn lookup resolves provider strings only when unambiguous. The handbook documents both result keys. `bb ci`: 2168 specs/0 failures/4547 assertions and 998 features/0 failures/2515 assertions (1 existing pending); `bb bean-gate verify isaac-6bq0`: PASS on the main squash.

main-sha: isaac-agent 00ddd4826bcfddaf5defa3ba16c53e6056e9f803
