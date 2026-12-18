---
# isaac-8hqz
title: grok OAuth token never refreshed (xai-token-sync dead since 2026-07-11)
status: draft
type: bug
priority: high
created_at: 2026-12-18T16:38:17Z
updated_at: 2026-12-18T16:38:17Z
---

## Observed (2026-12-18)
- grok OAuth token in ~/.isaac/auth.json expired 2026-12-14 04:36Z; grok down 4 days until manual `isaac auth login --provider grok` (~15:40Z).
- New token lifetime ~5-6h (`isaac auth status`: expires in 5h at 16:34Z), so grok will drop again ~21:40Z without a refresh.
- logs/xai-token-sync.log last line 2026-07-11T15:30Z; it previously refreshed every ~6h with rotating refresh token. No LaunchAgent or crontab entry for it found.
- While expired, grok returned empty content with `error nil` instead of an auth failure (see isaac-p6j0).

## Unknown (not traced)
- What ran xai-token-sync and why it stopped (removed LaunchAgent? moved into isaac?).
- Whether isaac itself is supposed to refresh grok OAuth via the refresh token, as it does (?) for chatgpt.
- Possible change from Micah's grok subscription update — unverified.

## Acceptance (draft)
- grok OAuth token is refreshed before expiry without human action; refresh is logged.
- Refresh failure raises an attention alert, not silent empty replies.

## Trace (2026-12-18 17:45Z, isaac-agent main 46134ff, NOT the deployed 5eb243f) — premise likely wrong
- Isaac refreshes OAuth in-process: `llm/auth/store.clj` `refresh-oauth-tokens!`, proactive 5-min lead, grok descriptor in `llm/auth/device_code.clj` (issuer auth.x.ai, scope includes offline_access). xai-token-sync was the older external mechanism; its silence since July is probably irrelevant.
- auth.json grok entry has a refresh token (86 chars) after the re-login.
- Still unexplained: why the token sat expired 2026-12-14 04:36Z through 12-18. No x.ai token-endpoint requests appear in server logs. Candidates: refresh failed and `refresh-provider-wall` swallowed it as a wall; refresh never triggered because turns were walled; old login had no refresh token.
- Test: current token expires ~21:40Z; a refresh should fire ~21:35Z. If auth.json `expires` advances then, refresh works and this bean shrinks to "why it failed on 12-14" + alerting.
