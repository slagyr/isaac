---
# isaac-7vdt
title: 'dispatch: skip candidate models whose provider is at its quota limit (read the quota cache)'
status: draft
type: feature
priority: normal
created_at: 2026-12-13T17:55:21Z
updated_at: 2026-12-13T17:55:21Z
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
