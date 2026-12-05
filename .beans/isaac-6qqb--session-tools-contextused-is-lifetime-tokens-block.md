---
# isaac-6qqb
title: 'session tools: context.used is lifetime tokens; blocked sessions invisible; blocked error blames provider'
status: draft
type: bug
tags:
    - agent
    - sessions
created_at: 2026-12-05T15:28:57Z
updated_at: 2026-12-05T15:28:57Z
---

## Problem
The session tools give a misleading view of a session's state. An agent asking "what does my context look like?" or "why is this job failing?" gets the wrong answer.

## Findings (zanebot, 2026-12-05, deployed isaac-agent 0e56835)

1. **`session__info` `context.used` is lifetime tokens, not context.**
   `src/isaac/agent/tool/session.clj` `build-session-state` reports `:used (:total-tokens session)`. `:total-tokens` is a running total of input + output across every turn the session has ever had. Live example: acp-cc54e857 reported `used 4,036,173 / window 1,000,000`. Its `session.edn` has `:total-tokens 4286878` = `:input-tokens 4256443` + `:output-tokens 30435`. The actual prompt size, `:last-input-tokens`, was 36,137.
   The CLI already does this correctly: `isaac sessions show` reports `Context 627,840 / 500,000 (126%)` using `:last-input-tokens`. The tool and the CLI disagree about the same field.

2. **Blocked sessions are invisible.**
   On 2026-11-18 07:31:56Z the `night-shift` session got `:block {:reason :compaction-failed}` with `:compaction {:consecutive-failures 3}`. Neither `session__info`, `session__list` nor `isaac sessions show` mentions the block. Every cron run after that (~300 of them, Nov 18 → Dec 5) failed straight away, and nothing surfaced it.

3. **The error blames the provider.**
   Those cron failures log `:cron/job-failed :outcome :unavailable :message "provider unavailable (blocked)"`. The provider was fine; the *session* was blocked. The wording points the reader at quota or provider problems.

4. **`cwd` is stale and inherited.**
   acp-cc54e857 (crew zane) reports `cwd /Users/zane/.isaac/crew/marvin`. Its `:name` is `2026-09-06-1844-se2d`, so the cwd looks like it was set when the session was created and never updated to match the crew. Needs a root-cause check before deciding what the fix is.

## Proposed behavior
- `session__info` `context`: `{:used <last-input-tokens> :window <model window> :percent n}` plus a separate `lifetime {:input :output :cache-read :cache-write :total}`. Never label a running total as "used".
- `session__info` / `session__list` / `isaac sessions show`: if a block is present, show it first: reason, since-when, consecutive compaction failures, and how to clear it.
- The cron/turn error for a blocked session names the session and the reason, e.g. `session night-shift blocked (compaction-failed since 2026-11-18T07:31Z)`, not "provider unavailable".
- Tool and CLI read context from one shared function so they cannot drift apart again.

## Open (why this stays draft)
- Root cause of the stale `cwd` (#4): set on creation from another crew? Copied on rename/migration?
- Should a blocked cron session alert after N consecutive failures (Discord/brief), or is that a cron-module bean? Leaning towards a separate bean.
- Is `:last-input-tokens` the right "used" value for providers that report cache reads separately (Claude: input + cache-read + cache-write)? Check what `turn.clj:301/357` stores for each provider.

## Acceptance (sketch)
- Scenario: a session with total-tokens 4,000,000 and last-input-tokens 36,000 reports context used 36,000.
- Scenario: a session with `:block {:reason :compaction-failed}` shows the block in session__info, session__list and `sessions show`.
- Scenario: a cron job whose session is blocked logs an error naming the session and the block reason, not "provider unavailable".
