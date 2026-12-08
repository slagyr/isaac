---
# isaac-fzmy
title: 'isaac-agent: slash commands skip the dispatcher; the previous model is only a hint'
status: in-progress
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-08T15:41:55Z
updated_at: 2026-12-08T15:52:18Z
---

## Why

Micah, 2026-12-08: "Lido needs to understand slash commands." In the bridge, `model-dispatch/route` runs before the slash check in `charge`, so `/status` on a crew with `:dispatch` spends a dispatcher call and posts an ack ("On it…") although no model answers it.

Also (Micah approved 2026-12-07, after dispatch stats showed 19 of 21 turns on Opus, many reasoned "previous was claude-opus-5-5"): tell the dispatcher the previous turn's model is a hint, not a reason, so a session doesn't stick to its first model.

## Design

- `isaac.agent.bridge.dispatch/route` returns the request untouched for slash input (`charge/slash?` semantics: input starting with `/`), logging `:dispatch/skipped :reason :slash` at info. No dispatcher call, no ack.
- The dispatcher prompt's line becomes `Previous turn model (a hint, not a reason): <id>`. Add one sentence to the system text: "The previous turn's model is context only; choose by what this prompt needs." Keep the JSON contract unchanged.
- Handbook: note both under Dispatch.

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch.feature`: both new scenarios pass with `@wip` removed. The other features stay green.
- [ ] Specs cover: slash input skips routing for every candidate form (ids, tags, :all, routers); the prompt line and system sentence.
- [ ] `bb ci` green on isaac-agent.

feature-baseline: isaac-agent 10da6a0f7a19a02cab3e7ead3deccdd124317511
feature-blob: isaac-agent features/bridge/dispatch.feature 5adffb70bcd9ef637d2cce77959adad0827a96eb


## Landed on main (2026-12-08)

main-sha: isaac-agent 8491854bc1905862f99e9a7c3cbeb63da011e73b

Acceptance: both dispatch scenarios enabled and passing; `bb ci` green (2180 specs, 1012 features, 1 unrelated pending); gate PASS on landed squash.
