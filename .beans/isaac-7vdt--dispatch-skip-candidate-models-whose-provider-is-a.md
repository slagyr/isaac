---
# isaac-7vdt
title: 'dispatch: skip candidate models whose provider is at its quota limit (read the quota cache)'
status: in-progress
type: feature
priority: normal
created_at: 2026-12-13T17:55:21Z
updated_at: 2026-12-13T18:02:00Z
---

Draft, 2026-12-13 (Micah via Zane). The dispatcher (pplx-decider-flash) picks among :routable models by description only, so it keeps choosing micah-sonnet when micah-claude is at 99% of its 7-day window.

## Wanted
- Before offering candidates, drop any model whose provider's cached quota report (isaac-7q4c: per-provider, 2 min TTL, also on disk at ~/.isaac/cache/quota) has a window with limited true. Never call the meter from dispatch; read the cache only. Missing/unknown/stale report = keep the candidate.
- Log :dispatch/candidate-dropped (info: model, provider, window).
- If all candidates drop, fall back to the crew model (existing :no-candidates path).

## Open (to confirm before planning)
- Does :model-fallback also cover a model the dispatcher chose? Unconfirmed.
- Whether the on-disk cache is fresh when no one calls provider__quota (only micah/tono/yopp-claude files exist, updated 10:49-10:50 today).
- A soft threshold (e.g. 95%) vs only limited:true.

## Decisions (2026-12-13, Micah + Zane)
- Micah: the length of the cache does not matter if the lookup is fast; a meter call can take about a second, so dispatch must never make one. Dispatch only reads the last held report.
- Held report = the report cache in `isaac.agent.quota` (`cache*`). Today it expires after 2 minutes and is refilled only when something calls the meter. For dispatch, the last report is read regardless of age. Do not delete the entry at 2 minutes; only the meter call path still honours the 2-minute freshness.
- A window counts as out of quota when `limited?` is true or `used-percent` >= 95, and its `resets-at` is still in the future. A reset window never counts.
- No held report, or status other than :ok = keep the model.
- Because nothing refills the cache on its own, dispatch kicks off a refresh in the background (not awaited, at most one in flight per provider) when a candidate's report is missing or older than 10 minutes. The turn is never delayed. Unit-spec this; no scenario.
- Log `:dispatch/candidate-dropped` at info with session, model, provider, window.
- Every candidate dropped = existing `:dispatch/skipped` `:no-candidates` path.
- Out of scope: whether `:model-fallback` covers a dispatcher-chosen model (separate bean if it does not); the claude on-disk cache under ~/.isaac/cache/quota.

## Acceptance
Feature: `isaac-agent/features/bridge/dispatch_quota.feature`, six scenarios, `@wip` on main at bc2df0d. Remove `@wip`; all pass.
- [ ] New gherclj steps (spec/isaac/agent, next to the quota steps): `the quota report held for provider {string} is:` (table: id, used-percent, limited?, resets-at; seeds the report cache with status :ok at the current time) and `the quota report held for provider {string} is unknown` (status :unknown). The scenarios use the existing `the current time is` step; if that step must come after the root exists, put it where it works and keep the step wording.
- [ ] The Background declares a second provider `rook` of type `:grover`. If the grover provider type cannot be declared twice, say so on the bean and adjust the Background only, not the scenario intent.
- [ ] Unit spec: dispatch never calls the meter; a stale report (older than 2 minutes) is still read; missing or old report triggers one background refresh.
- [ ] `bb ci` green.


feature-baseline: isaac-agent bc2df0dbe6c6b62cbfe2125fbac39724da93e458
feature-blob: isaac-agent features/bridge/dispatch_quota.feature dec49ce8b5e99f394e521abd3a4c3769e5296fd3

## Worker checkpoint (2026-12-13)
Done: quota held-report lookup/background refresh, dispatch filtering/logging, feature steps and six scenarios green. Rebased isaac-agent bean/isaac-7vdt on origin/main and pushed at 3ae9a5b; post-rebase `bb ci` green (2434 specs, 1077 features, 1 existing pending) and `bb bean-gate verify isaac-7vdt --dir isaac-agent=../isaac-agent-isaac-7vdt` PASS. The session-store timing test at `isaac-agent/spec/isaac/agent/session/store/sidecar_impl_spec.clj:244` was intermittently red under load, then green on full rerun.
Next: complete bean and clean up bean branch. Resume with `beans update isaac-7vdt --status=completed` from isaac clone.

## Landed on main (2026-12-13)

main-sha: isaac-agent c90c55cce01da02fb5426621cdc4e04c03d1abb3
