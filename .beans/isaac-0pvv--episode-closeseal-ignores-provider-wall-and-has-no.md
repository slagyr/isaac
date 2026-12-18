---
# isaac-0pvv
title: Episode close/seal ignores provider wall and has no fallback (gist-model)
status: draft
type: bug
priority: normal
created_at: 2026-12-18T17:40:49Z
updated_at: 2026-12-18T17:40:49Z
---

## Observed (2026-12-18)
- chatgpt out of quota (7-day 100%, resets 2026-12-21 22:28Z). Server log flooded: ~316 llm/http-error 429, ~152 `episodes/close-failed` per 2000 lines, plus `episodes/seal-failed`.
- Episode close/seal uses `:episodes :gist-model` (was :gpt-luna) directly: it does not consult the provider wall and has no fallback chain, so every close retries against a dead provider and logs at error/warn.
- Stopgap applied: `config/isaac.edn` gist-model -> :micah-haiku (backup ~/.isaac/isaac.edn.pre-1218-gist). Unsealed episodes from the outage window may need re-sealing.

## Unconfirmed
- Exact retry cadence and whether failed closes are retried or dropped (not traced in isaac-episodes).

## Acceptance (draft)
- Episode close/seal honors the provider wall and supports a fallback chain for gist-model (like crew :model-fallback).
- Walled-provider failures are logged once per wall, not per attempt.
- Episodes that failed to seal during a wall are sealed after recovery.
