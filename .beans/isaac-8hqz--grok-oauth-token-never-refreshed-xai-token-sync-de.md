---
# isaac-8hqz
title: Log auth/refreshed when an OAuth token refresh succeeds
status: in-progress
type: task
priority: normal
created_at: 2026-12-18T16:38:17Z
updated_at: 2026-12-18T23:44:41Z
---

## Resolution of the original report (2026-12-18)
Not a refresh bug. Isaac refreshes OAuth on demand: `refresh-oauth-tokens!` (`isaac-agent` `src/isaac/agent/llm/auth/store.clj`) runs when a request resolves access and the token expires within 5 minutes (`refresh-lead-time-ms`). The grok token refreshed at 21:42:36Z (expiry 21:47:35Z -> 03:42:36Z), but the success path logs nothing, so server.log looked like nothing happened. xai-token-sync is obsolete. The 12-14 expiry through 12-18 outage is a separate question, tracked by the failure/alert work (isaac-p6j0).

## Scope
On successful refresh in `refresh-oauth-tokens!`, log once at info: `:auth/refreshed` with `:provider` and the new `:expires` instant. Never log access or refresh tokens. Do not log when no refresh was needed. Failure paths unchanged.

## Acceptance
- Scenarios in `isaac-agent` `features/llm/auth/oauth_refresh.feature` (the two `@wip` scenarios at the end): success logs `:auth/refreshed` with provider and no secrets; a still-valid token logs nothing.
- Worker adds the missing step `<provider> oauth token is valid for N seconds` and removes `@wip`.

## Original observations (history)
## Observed (2026-12-18)
- grok OAuth token in ~/.isaac/auth.json expired 2026-12-14 04:36Z; grok down 4 days until manual `isaac auth login --provider grok` (~15:40Z).
- New token lifetime ~5-6h (`isaac auth status`: expires in 5h at 16:34Z), so grok will drop again ~21:40Z without a refresh.
- logs/xai-token-sync.log last line 2026-07-11T15:30Z; it previously refreshed every ~6h with rotating refresh token. No LaunchAgent or crontab entry for it found.
- While expired, grok returned empty content with `error nil` instead of an auth failure (see isaac-p6j0).


feature-baseline: isaac-agent 513da6cb69c8bd6e668f56e2a66b869b4e5bd44f
feature-blob: isaac-agent features/llm/auth/oauth_refresh.feature d1ae15ce0d0b9c64556409bf67adb393d97ea2e4 39,51

## Checkpoint (2026-12-18)

Done: success path of `refresh-oauth-tokens!` logs `:auth/refreshed` once at info with `:provider` and new `:expires`. Added step `{provider} oauth token is valid for {seconds} seconds`. Removed both `@wip` tags. Focused feature (7 examples) and store spec (17 examples) green.

Next: full `bb ci` on the worktree, then `bb bean-gate verify isaac-8hqz` from the isaac clone and land on exit 0.

Resume: `/Users/zane/agents/isaac/work-1/isaac-agent-8hqz` branch `bean/isaac-8hqz`, `src/isaac/agent/llm/auth/store.clj:117`.
