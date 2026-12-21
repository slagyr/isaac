---
# isaac-jyih
title: 'isaac-cron: companion to the agent weather stack (deferred completion, pin bump)'
status: todo
type: bug
priority: normal
created_at: 2026-12-21T15:25:59Z
updated_at: 2026-12-21T15:25:59Z
blocked_by:
    - isaac-27hr
---

Status: draft; no commit, push or deployment. Base isaac-cron `d13d04e2554c471430f3ef095013e7c09bd2bc9e`. One unapplied combined source+spec diff: `cron-stack.diff`. Apply and review after BEAN-agent lands; bump isaac-agent and isaac-agent-spec git SHAs in both `bb.edn` and `deps.edn` to its newly released SHA. The scratch `:local/root ../isaac-agent[/spec]` repoint was **not** included in the diff.

Combines cron-deferred-completion (cumulative with cron-empty-reply), turn-reply-persist, turn-reply-retention, weather-resume-close, weather-long-outage-fix. Focused integration and suites in README; per-scenario acceptance in the originating BEAN drafts. A held queued tick settles on its comm or via persisted record after restart; the first weather park does not fail or lose the held id. Skip additional ticks through an arbitrarily long park; reconcile and deliver stored reply once on recovery, clear the text, then fire the new tick.

Open decisions for Micah: agent's **8-day reply TTL** must cover the next cron tick; agent's **30-minute orphan threshold** must never close a genuinely live park. Cron deliberately no longer enforces its former 30-minute *parked-hold* cap. An indefinitely parked job needs explicit operator recovery, not an age-based discard. Cron JVM feature harness may exit 124 after 30/0 passing scenarios due to pre-existing 60-second JVM exit lag; document rather than silently calling it green.

## Approval (Micah, 2026-12-21)

Approved with the agent bean (30-min orphan threshold, 8-day reply sweep). Lands second.

## Rebase required

Built on isaac-cron d13d04e; origin/main is now e3b0955. Rebase cron-stack.diff, re-prove, and pin the released agent SHA. Patch: ~/agents/zane-lab/experiments/weather-series-stack/cron-stack.diff.
