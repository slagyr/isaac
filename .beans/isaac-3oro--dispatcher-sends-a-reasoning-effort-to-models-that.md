---
# isaac-3oro
title: Dispatcher sends a reasoning effort to models that do not accept one; every dispatch falls back
status: in-progress
type: bug
priority: high
created_at: 2026-12-09T22:04:59Z
updated_at: 2026-12-09T22:20:29Z
---

## What happens

Since isaac-agent 0.1.104 the chat-model dispatcher builds its request with a fixed `:effort 1` (`bridge/dispatch.clj`, `select-model`, added by isaac-xucl). On a Responses-API provider that puts a `reasoning` block in the request whatever the dispatcher model's config says.

A dispatcher model configured with `:allows-effort false` (a non-reasoning model) is then rejected by its provider with HTTP 400. The dispatcher logs `:dispatch/fallback :reason :error :error :api-error` and the turn runs on the crew's default model. Routing is silently off for that crew.

Seen on skiff on 2026-12-09: both dispatched turns after the upgrade fell back this way. The request body keys were `(:input :instructions :model :reasoning :store :stream)`. The same dispatcher model routed normally before the upgrade.

## Expected

The dispatcher asks for low effort only when the dispatcher model accepts an effort setting. A model with `:allows-effort false` gets a request with no reasoning block, as an ordinary turn on that model does.

## Scenarios

In isaac-agent, `features/bridge/dispatch_effort.feature`:

| Scenario | State |
| --- | --- |
| a dispatcher model that accepts effort is asked for the lowest | passes today; must keep passing |
| a dispatcher model with allows-effort false is sent no effort | @wip |
| the fallback line carries the provider's message | @wip |

No new steps: every step is already defined.

## Acceptance

- [ ] The two @wip scenarios in `features/bridge/dispatch_effort.feature` pass with the tag removed.
- [ ] The first scenario in that file still passes.
- [ ] The dispatcher decides whether to send effort the way an ordinary turn does (`:allows-effort` on the model config), not with a rule of its own.

## Notes

Found by Micah's planner session while checking dispatch after the 0.1.104 deploy. Related: isaac-kw08 (CLI and queued turns skip the dispatcher), which is why the deploy rehearsal did not catch this.

feature-baseline: isaac-agent f2fccc11e6e616f962db05a24b729db5ff4e4ca6
feature-blob: isaac-agent features/bridge/dispatch_effort.feature df1a519460d08142cbff55d235b6f9624df0bbb1

## Landed on main (2026-12-09)

Dispatcher effort now uses the same model-config capability check as an ordinary turn. Provider failures preserve their message in the fallback log. `bb ci`: 2203 specs and 1026 feature examples, zero failures (one unrelated pending). Bean gate passed on the landed tree.

main-sha: isaac-agent f04b28a1dfbde63da0b45775c61c8a99dbeed7b8
