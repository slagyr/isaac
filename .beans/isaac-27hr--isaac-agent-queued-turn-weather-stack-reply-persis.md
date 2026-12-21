---
# isaac-27hr
title: 'isaac-agent: queued-turn weather stack (reply persistence, orphan sweep 30 min, 8-day reply TTL, parked admission)'
status: todo
type: bug
priority: normal
created_at: 2026-12-21T15:25:59Z
updated_at: 2026-12-21T15:25:59Z
---

Status: draft; no commit, push or deployment. Base isaac-agent `fa1e9095d122c3f0169a83ada36d39ffa0c93cf5`. One unapplied combined source+spec diff: `agent-stack.diff`. Apply on fresh origin/main, review, run gate, land the agent release before changing cron's dependency pin.

This combines, in order, turn-reply-persist, turn-reply-retention, weather-resume-close, suspended-record-sweep, parked-admission. Their individual BEAN-agent drafts and specs contain scenario-level acceptance; the integrated stack's focused RED/GREEN stages and full suite are recorded in README. Behavior: persist comm-less queued replies (max 32768 chars), clear on delivery/session deletion/8-day TTL; close weather-resumed parked records and link boot resumes; sweep orphaned suspended records without disturbing live weather markers; queue direct and worker admission behind parked continuation while preserving arrival and delivery order.

Open decisions for Micah: **8-day stored-reply sweep** (weekly cadence plus one day, second copy of text remains until cleared); **30-minute orphan threshold** (strictly older, no live marker; malformed timestamps untouched). Review privacy and operational recovery of genuinely orphaned weather parks. Cron's companion bean lands second and pins the released agent SHA (agent and agent-spec). No local/root dependency is shipped.

## Approval (Micah, 2026-12-21)

Approved: 30-minute orphan threshold and 8-day stored-reply sweep, as written above.

## Rebase required

Built on isaac-agent fa1e909; origin/main is now 5f1c2dc (0.1.110+). Rebase experiments/weather-series-stack/agent-stack.diff onto current main, re-run RED/GREEN and the full suite before landing. Patches live in ~/agents/zane-lab/experiments/weather-series-stack (agent-stack.diff).
