---
# isaac-3oro
title: Dispatcher sends a reasoning effort to models that do not accept one; every dispatch falls back
status: draft
type: bug
priority: high
created_at: 2026-12-09T22:04:59Z
updated_at: 2026-12-09T22:04:59Z
---

## What happens

Since isaac-agent 0.1.104 the chat-model dispatcher builds its request with a fixed `:effort 1` (`bridge/dispatch.clj`, `select-model`, added by isaac-xucl). On a Responses-API provider that puts a `reasoning` block in the request whatever the dispatcher model's config says.

A dispatcher model configured with `:allows-effort false` (a non-reasoning model) is then rejected by its provider with HTTP 400. The dispatcher logs `:dispatch/fallback :reason :error :error :api-error` and the turn runs on the crew's default model. Routing is silently off for that crew.

Seen on skiff on 2026-12-09: both dispatched turns after the upgrade fell back this way. The request body keys were `(:input :instructions :model :reasoning :store :stream)`. The same dispatcher model routed normally before the upgrade.

## Expected

The dispatcher asks for low effort only when the dispatcher model accepts an effort setting. A model with `:allows-effort false` gets a request with no reasoning block, as an ordinary turn on that model does.

## Acceptance

- [ ] A scenario: a dispatcher model with `:allows-effort false` on a Responses-API provider routes a turn, and the request carries no reasoning setting.
- [ ] A scenario or spec: a dispatcher model that accepts effort is still asked for the lowest effort.
- [ ] The fallback log line carries the provider's error message, not only `:api-error`, so the cause can be read from the log.

## Notes

Found by Micah's planner session while checking dispatch after the 0.1.104 deploy. Related: isaac-kw08 (CLI and queued turns skip the dispatcher), which is why the deploy rehearsal did not catch this.
