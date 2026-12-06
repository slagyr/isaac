---
# isaac-grog
title: 'isaac-agent: the dispatcher''s call finds OAuth logins'
status: completed
type: bug
priority: high
tags:
    - dispatch
created_at: 2026-12-06T22:05:21Z
updated_at: 2026-12-06T22:22:48Z
parent: isaac-yet0
---

## Why

On the first live turn after dispatch shipped (2026-12-06), the dispatcher call failed with `:dispatch/fallback :reason :error :error :auth-missing`, and the turn fell back to the crew's model. The dispatcher model ran on an OAuth (device-login) provider, and turns on that same provider work.

Cause: the turn path wraps the provider with per-turn runtime values (`isaac.agent.drive.request/augment-provider`: `:root`, `:session-key`, `:context-window`) before calling it. OAuth providers find their saved login under `:root` (`isaac.agent.llm.api.openai.shared/oauth-auth-root`). `isaac.agent.bridge.dispatch/select-model` calls `api/chat` on the bare provider from `resolve-crew-context`, so it has no `:root`, finds no tokens, and reports `:auth-missing`. API-key providers are unaffected. Scenarios didn't catch it because simulated providers skip the auth check.

Decision (2026-12-06, Micah): fix it now; meanwhile the host's dispatcher runs on an API-key provider.

## Design

- In `select-model`, give the dispatcher's provider the same runtime values a turn gets: `:root` (from `nexus` or the config, as `drive.request` resolves it), `:session-key`, and the dispatcher model's context window. Reuse `augment-provider` rather than copying it.
- This covers both the routing call and the ack-only call (`:ack true` with no candidates), which share `select-model`.
- No change to the answer format, fallbacks or logging.

## Acceptance

- [ ] Spec: with an OAuth (device-login) provider whose tokens are saved under the Isaac root, the dispatcher's call resolves the login and routes (no `:auth-missing`). Use a stubbed HTTP response; no live call.
- [ ] Spec: the provider the dispatcher calls carries `:root` and `:session-key`, for both a routing dispatch and an ack-only dispatch.
- [ ] Existing dispatch features stay green; `bb ci` green on isaac-agent.

## Exceptions

New specs only. No existing feature scenario may change. Adding new scenarios or steps is allowed if the worker finds a way to cover the OAuth path in a feature.


## Implementation (2026-12-06)

- `isaac-agent` branch `bean/isaac-grog`, commit `c97a2e495f3e9a90bf6d47eeb34b2fc2ff3360d3`: select-model augments the dispatcher provider with the turn root, session key, context window, and model overrides.
- New dispatcher specs verify saved OAuth tokens with a stubbed SSE response, routing and ack-only provider config. No feature files changed.
- `bb spec spec/isaac/agent/bridge/dispatch_spec.clj`: 24 examples, 0 failures. `bb ci` on isaac-agent: 2158 specs / 996 features, 0 failures (1 pre-existing pending).
- `bb bean-gate verify isaac-grog --dir isaac-agent=../isaac-agent-isaac-grog`: exit 2, no feature-baseline; verification required.



## Landed on main (2026-12-06)

main-sha: isaac-agent 714bfb2318acbd04198c2c578262ae1eead1dd7f

Verification: clean branch tree, stubbed OAuth SSE login and routing/ack runtime-context specs; targeted specs 24/0; bb ci 2158 specs/0 and 996 features/0 (1 pre-existing pending). No feature edits. Foundation pin edc1848 reachable on origin/main. Existing Thread/sleep in dispatch_spec.clj:68 predates this change; historical test smell for follow-up.
