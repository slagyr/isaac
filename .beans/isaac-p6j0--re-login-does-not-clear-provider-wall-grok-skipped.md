---
# isaac-p6j0
title: Re-login does not clear provider wall (grok skipped after OAuth refresh)
status: in-progress
type: bug
priority: high
created_at: 2026-12-18T16:17:09Z
updated_at: 2026-12-18T17:44:15Z
---

## Observed (2026-12-18)
- grok OAuth token expired 2026-12-14; `isaac auth status` -> EXPIRED. Micah re-ran `isaac auth login --provider grok` ~15:40Z; status -> authenticated, quota 1%.
- After re-login, every grok turn is still skipped before any request is sent: `:turn/model-fallback :reason :wall :skipped-model "grok-4.7"` (e.g. 15:52:32Z, session hopeful-egret), falling to gpt-sol (429, out of quota). No `llm/http-request` to grok.
- Hourly `:attention/provider-throttled :provider "grok"` continues (latest 15:33Z).
- Earlier (before re-login) grok turns returned empty content with `error nil` (assistant-content-chars 0) instead of an auth error.
- Scrapper: model gpt-sol, fallback only [grok-4-7] -> no working route.

## Update 2026-12-18 16:35Z
- Wall lifted on its own: real grok `chat/stream-request`s resumed at 16:20:22Z (prowl), ~28 min after the last observed skip (15:52:32Z). Consistent with the 30-min default wall expiring, NOT with re-login clearing it.
- Narrowed bug: a successful `isaac auth login --provider <p>` should clear that provider's wall immediately; today it had no effect for ~40 min.
- Confirmed working after expiry: `grok-4-7-fast` (grok-4.7 over OAuth, effort 1) replied in ~1.2s, session Swift Lizard, no fallback.
- Token refresh split out to its own bean.

## Hypotheses (UNCONFIRMED — root cause not traced)
1. Wall state for provider keyed in memory is not cleared by credential refresh/re-login.
2. Wall expiry (default 30 min; auth 5 min) is longer/re-armed by empty-response stalls.
3. Empty grok responses should have surfaced as auth failure, not silent empty.
Deployed build 0.1.32 (5eb243f) not found in any local checkout; verify against that SHA.

## Also
- xai-token-sync.log last wrote 2026-07-11; nothing refreshes the grok token (expires within days).
- Untested: config/models/grok-4-7-fast.edn (grok-4.7 over OAuth, effort low).

## Acceptance (draft)
- Re-login (or successful token refresh) clears the grok wall; next grok turn reaches the API.
- Empty/401 grok response classified as auth failure with attention alert.

## Trace (2026-12-18 17:45Z, isaac-agent main 46134ff, NOT the deployed 5eb243f)
- Walls live in an in-process atom: `isaac.agent.drive.provider_wall/walls*` (`record-wall!`, `active-wall`). Only `clear-walls!` resets it, and that is a test hook.
- `isaac auth login` runs in a separate CLI process, so it cannot touch the server's atom. That explains why the 15:40Z re-login had no effect and the wall only expired by time (30 min default).
- Fix direction: the server clears a provider's wall when that provider's stored tokens change (watch auth.json / token identity in `active-wall`), or login signals the server. Confirm against deployed build first.

## Checkpoint (2026-12-18, scrapper@bean-isaac-p6j0)

Done: wall records the auth.json credential it was recorded against; active-wall forgets it when that entry changes. Drive records a wall even with no fallback chain, and reads it through the Isaac root + fs. Features green: provider_wall_login, provider_walls, model_fallback (22 examples, 0 failures).

Next: acceptance bullet 2 — empty/401 grok response classified as auth failure with attention alert. Resume at src/isaac/agent/drive/provider_wall.clj:57 (auth-response?) and features/llm/provider_wall_login.feature (no scenario for that bullet yet — contract only covers login clearing the wall). Then bb ci, gate, land.

feature-baseline: isaac-agent a0f4ffe60a48a5552320bb8509294ceeda05988f
feature-blob: isaac-agent features/llm/provider_wall_login.feature 1828820bfbfc3c24d0729fdb0fd15f00f5c87f66
