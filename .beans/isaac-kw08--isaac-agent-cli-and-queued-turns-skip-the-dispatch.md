---
# isaac-kw08
title: 'isaac-agent: CLI and queued turns skip the dispatcher; a router as the crew''s model crashes there'
status: draft
type: bug
priority: high
tags:
    - dispatch
created_at: 2026-12-08T18:50:48Z
updated_at: 2026-12-08T18:50:48Z
---

## Why

Found 2026-12-08 while rehearsing isaac-agent 0.1.104 on a copy of skiff's config. isaac-b843 made a router a model alias and says dispatch happens "anywhere a model is named". On the CLI prompt path it does not.

- A crew whose `:model` is a router (`{:dispatch {:dispatcher … :candidates […]}}`, no `:provider`), prompted with `isaac prompt -c <crew> -m "Say pong"`, fails with: `No implementation of method: :build-prompt of protocol: #'isaac.agent.llm.api.protocol/Api found for:` (nil). The same crew sent as a queued prompt (`isaac prompt --queue`) never finishes its turn.
- A crew with crew-level `:dispatch`, prompted the same two ways, answers on the crew's own model and logs no `:dispatch/routed`, `:dispatch/skipped` or `:dispatch/fallback`. The dispatcher is never called.

Likely cause, not confirmed: `isaac.agent.bridge.core/dispatch!` calls `model-dispatch/route` only for request maps. The CLI and the turn queue hand it a prebuilt charge, which skips routing, so a router alias reaches the provider lookup unresolved.

## Scope (draft)

- Turns started by `isaac prompt`, `isaac prompt --queue` and hails go through the same routing as comm turns.
- A router alias never reaches the provider lookup. If routing cannot run, the turn falls back to the crew's model with a `:dispatch/fallback` warning instead of crashing.

## Acceptance

Written when this bean is promoted from draft, with scenarios.
