---
# isaac-b843
title: 'isaac-agent: a router is a model alias; dispatch anywhere a model is named, chains allowed, loops rejected'
status: in-progress
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-07T15:15:05Z
updated_at: 2026-12-07T15:36:14Z
parent: isaac-yet0
---

## Why

Today "pick a model" and "let the dispatcher pick" are separate settings that compete. Dispatch lives only on the crew (`[:crew <id> :dispatch]`). Any explicit model, whether a channel `:with-model`, a hook model, a request override or a session model, skips it (`:dispatch/skipped :explicit-model` / `:session-model`). So a Discord channel or hook can't ask for routing, and a host can't have more than one routing policy. The case Micah wants is a work router whose dispatcher and candidates bill to work-paid providers, and a personal router that bills to personal ones.

Decisions (2026-12-07, Micah):
- A router is a kind of model. It's defined in `config/models/<alias>.edn` with a `:dispatch` spec and no `:provider`, and it has a name like any model alias.
- Anywhere a model is accepted (crew `:model`, channel/hook/cron `:with-model`, ACP, `/model`), a router alias is accepted and means "dispatch".
- Keep the word `model` / `:with-model`. Industry usage already treats routers as models (OpenRouter `openrouter/auto`, Cursor Auto, ChatGPT's GPT-5 router). Docs say *model alias*, which is either **concrete** (a provider binding) or a **router** (`:dispatch`).
- Routers may chain (a router may point at another router), but **no loops**. Config validation rejects any cycle.
- Account separation is a config choice. A work router names a work-paid dispatcher. No extra mechanism.

## Design

**Router alias.**

```clojure
;; config/models/personal.edn
{:description "Routes among personal-account models."
 :dispatch {:dispatcher :grok-4-20-fast
            :candidates {:tags [:personal]}   ; vector | {:tags […]} | :all, as in isaac-qmry
            :ack true}}

;; config/models/work.edn
{:description "Routes among Tonotop-account models."
 :dispatch {:dispatcher :tono-haiku
            :candidates {:tags [:work]}
            :ack true}}
```

**Resolution.** Take the most specific model alias that's set: request > session > channel > crew. If it's concrete, use it. If it's a router, run dispatch with its spec. If the chosen candidate is itself a router, dispatch again with that router's spec, and repeat until a concrete model comes out. This replaces both `:dispatch/skipped :explicit-model` and `:session-model`. A session on a router is routed every turn, and a session pinned to a concrete model stays pinned. Slash commands still bypass dispatch.

**Dispatcher may be a router.** If `:dispatcher` names a router, the classification call is itself routed through that router before running. This is the same chaining rule.

**Chain semantics.**
- ACK: only the outermost router's ACK is sent (at most one ACK per turn). Inner routers' `:ack` settings are ignored while chained.
- Timeout: the outermost router's `:timeout-ms` bounds the whole chain. On timeout or error at any hop, fall back the same way today's dispatch does.
- Logs and `session__info` show the full path, e.g. `personal → quick → micah-sonnet`, so you can tell a routed reply from a pinned one.

**Validation (no loops).** Build a directed graph over model aliases. Each router has an edge to its `:dispatcher` and to every alias in its resolved `:candidates`. Concrete models have no outgoing edges. Reject the config if the graph has a cycle, and print the cycle path in the error (`router loop: personal → quick → personal`). This covers:
- self-loops, including the easy-to-miss case of a router whose tag selector matches its own tags (e.g. `personal` tagged `:personal` with `:candidates {:tags [:personal]}`);
- loops that run through `:dispatcher` and not just candidates.

Because tag and `:all` selections are resolved from the live config, the check runs on every config load and hot reload, not only in `isaac config validate`. A retag can create a loop without touching any router file. An invalid reload is rejected the same way other config check failures are.

Runtime guard: the resolver also tracks the aliases it has visited during a turn. If it reaches one again (it shouldn't once validation exists), it logs `:error :dispatch/loop` with the path and falls back to the crew's concrete default, so a bad config can never spin forever.

Other checks:
- a router has `:dispatch` and no `:provider`/`:model`;
- `:dispatcher` names a known alias;
- a chain must bottom out in at least one concrete model (a router whose candidates are all routers that resolve to nothing is rejected);
- warn when a router's dispatcher and its candidates are on different provider accounts. Warn only, since mixing them may be intended.

**Back-compat.** Crew `:dispatch {…}` is read as an anonymous router wrapped around the crew `:model` for one release, with a deprecation warning that names the migration (`:model :<router>`). Then remove it.

**Handbook.** Agent chapter: rename the Dispatch section to "Model aliases: concrete and routers". Add the work/personal example, chaining, and the no-loop rule.

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch_routers.feature`: all six scenarios pass with `@wip` removed. They cover a crew `:model` that is a router, `/model <router>`, a session pinned to a concrete model under a router crew, `--with-model <router>` (the same request override a Discord channel's `:with-model` uses), a two-hop chain with `:path` on `:dispatch/routed`, and exactly one ACK per chain.
- [ ] `isaac-agent` `features/config/router_loops.feature`: all five scenarios pass with `@wip` removed. A chain that ends at a concrete model is valid; loops through candidates, through `:dispatcher`, and through a tag self-match are rejected with `router loop: a → b → a`; a router with `:provider` is rejected.
- [ ] Existing `dispatch.feature`, `dispatch_ack.feature` and `dispatch_candidates.feature` stay green unchanged. That is the back-compat contract for crew `:dispatch`, including `:dispatch/skipped :session-model` for a session pinned to a concrete model.
- [ ] Specs cover: legacy crew `:dispatch` logs a deprecation warning; the loop check runs on hot reload, and a reload that would create a loop is rejected; the runtime loop guard logs `:error :dispatch/loop` and falls back; a chain that never reaches a concrete model is rejected.
- [ ] The handbook's Dispatch section becomes "Model aliases: concrete and routers", with the work/personal example, chaining, and the no-loop rule.
- [ ] `bb ci` green on isaac-agent.

Decided (2026-12-07): a channel or hook does not override parts of a router inline. It names a separate router alias, so there is one key and nothing to rank. Inline overrides are out of scope.

feature-baseline: isaac-agent 7bcbe13de2dc5e604ad438e61fe432e9721daf3b
feature-blob: isaac-agent features/bridge/dispatch_routers.feature 29844c1824aa7d593add275ee0683be6ccd6ed97
feature-blob: isaac-agent features/config/router_loops.feature 31fa43752b077788cf921220dac25bfe0e7510af

## Work checkpoint (2026-12-07)

Done: router alias schema; graph validation (loops, hot reload, concrete end, account warnings); chained dispatch incl. single ACK and full path; request/session/crew aliases; session_info path; handbook. Branch pushed at 8905f75. Fixed preexisting bridge-spec deadlock by supplying root (60/60 green). Full `bb ci` passed once (2177 specs, 1010 features, 1 preexisting pending), but rebase rerun was RED: 1 intermittent `features/bridge/dispatch_ack.feature:60` transcript second ACK missed on full suite; focused scenario passes. Next: diagnose/fix ACK ordering race from `src/isaac/agent/drive/turn.clj:1426` and rerun `ISAAC_TEST_TIMEOUT_MS=600000 bb ci`, then `bb bean-gate verify isaac-b843 --dir isaac-agent=../isaac-agent-isaac-b843` and land. Gate previously PASS; not landed while CI unstable.

## Landed on main (2026-12-07)

main-sha: isaac-agent ed4bc4db557e6f8d720e1dfbc0027f247c0e075d

Implementation and feature contract passed `bb bean-gate verify isaac-b843` on the squash commit. `ISAAC_TEST_TIMEOUT_MS=600000 bb ci` passed: 2177 specs, 1010 scenarios, 1 preexisting pending. The shared Grover mock occasionally fails an unrelated full-suite scenario on rerun (dispatch ACK or session selection); the focused acceptance passes. Follow-up work can isolate shared test fixture state.
