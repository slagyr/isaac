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

## Rebased and planned (2026-12-22, Zane)

Status: scenarios are committed `@wip` and baselined below. **Hold dispatch: open item 1 needs Micah's answer.** Until then a worker can't get `bb ci` green, because it may not edit the scenario that fails.

**Patch.** `~/agents/zane-lab/experiments/weather-series-stack/agent-stack.rebased.diff`, base isaac-agent `f86b56d` (main). It replaces `agent-stack.diff`, which no longer applies. It holds src and specs only: no step definitions, no features.

**What changed in the rebase**

- `turn/store.clj`, `turn/queue.clj`: `swap-turn!` sits beside main's `transition-turn!` and takes main's `with-turn-lock` (isaac-jenx) instead of the old JVM-only `locking`.
- `finish-parked!` and the orphan sweep close records with `transition-turn!` from `:suspended`, not `update-turn!`, so they can't overwrite a record something else has just closed.
- The spec "leaves a parked subagent record to its observer" contradicted main. Main now closes a suspended child record at boot and links it with `:resumed-by`. The example asserts main's behaviour.
- **Fix beyond the lab patch.** A message sent to a parked session was absorbed by the weather resume if no queue tick came between the message and the sweep. The parked turn then stored the answer to that message as its own reply, and the sender got nothing. `drive/turn.clj` now has `resuming-turn?`, which covers boot and weather resumes. There is a new example in `parked_admission_spec`, and scenario `parked_records.feature:214` covers it.

**Results on the rebased tree**

- RED (specs on main's src): `worker_spec`, `reply_retention_spec` and `suspended_record_sweep_spec` don't load (missing vars); `cli_spec` 45/1, `weather_resume_spec` 8/5, `resume_spec` 29/2, `parked_admission_spec` 2/2. These were measured before the subagent example was corrected and before the absorption example was added.
- GREEN: `worker_spec` 59/0, `reply_retention_spec` 13/0, `cli_spec` 45/0, `weather_resume_spec` 8/0, `resume_spec` 29/0, `suspended_record_sweep_spec` 6/0, `parked_admission_spec` 3/0.
- Scenarios, run in scratch with the one new step stubbed in: 16/0 on the patched tree; 13 of 16 fail on main. The three that already pass on main are guards: `stored_replies:40`, `parked_records:68`, `parked_records:137`.
- Full `bb ci`: specs 2506/0; features 1089/1 (the one failure is open item 1). **Not green until that is settled.**

**Scenarios** (16)

`features/turn/stored_replies.feature`

| line | covers |
|------|--------|
| 22 | a comm-less queued turn stores its final reply on its record |
| 40 | guard: a reply its live comm received is not copied |
| 61 | coalesced requests: one copy, on the record that ran |
| 92 | session delete drops that session's stored replies only |
| 124 | the approved **8-day TTL**, strictly older; exactly eight days is kept |
| 157 | the hourly expiry task is scheduled |

`features/turn/parked_records.feature`

| line | covers |
|------|--------|
| 23 | the weather sweep finishes the parked record and stores the reply |
| 48 | a resume that fails closes the record with its reason |
| 68 | guard: walling again leaves the record parked |
| 90 | a boot resume closes the parked record and links both ways |
| 119 | the approved **30-minute orphan sweep**: closed, with no invented reply |
| 137 | guard: exactly thirty minutes is left alone |
| 151 | a live marker keeps the newest parked record; older strays are closed |
| 187 | new input can't overwrite a parked session's marker |
| 214 | waiting input runs after the parked turn, and each keeps its own reply |
| 245 | a boot resume runs first and doesn't absorb waiting input |

**New step** (1): `When stored replies are expired at "<iso>"`. It calls `worker/expire-tick!` with that time, under the feature's root and fs. No existing step reaches the expiry pass. The worker writes it in `spec/isaac/agent/turn/queue_steps.clj`.

**Spec-only** (not frozen as scenarios)

- The 32768-character bound and its truncation flags: the table would need a 32 KB cell.
- No reply stored for blank or non-text content.
- Malformed or missing timestamps are left alone, in both the TTL and the orphan sweep.
- A second boot doesn't rewrite a repaired record.
- `swap-turn!` store semantics.

**Open for Micah**

1. **Blocks the work. Parked admission breaks an existing scenario on main:** `features/llm/provider_wall_login.feature:26` (isaac-p6j0), "a fresh login clears the wall so the next turn reaches the provider".
   - It walls a turn on session `trash-can`, logs in again, then sends a second message on the **same** session and expects a reply at once. That session is parked, so with this patch the second message waits for the parked turn. The scenario fails every time on the patched tree and passes on main.
   - In use: after a fresh login, a message to a parked session waits until the parked turn's `retry-at`.
   - Pick: send the scenario's second message on another session. It still proves that a login clears the provider's wall, and passes on both trees (tried in scratch). The planner makes that edit on main before dispatch. If a fresh login should also wake parked turns at once, that is a follow-up bean.
2. **Cancelling a parked turn leaves its record `:suspended`.** `cancel!` clears the marker only. The orphan sweep runs only at boot, so until then `isaac turns` shows it suspended, and with isaac-jyih a cron job holding that turn skips every tick. Confirmed in scratch. The patch does not address this. Pick: cancel also closes the parked record as `:cancelled`; the next cron tick then fires.
3. **Coalescing is lost during a park.** A queue tick moves the first waiting message of a group to `:held`, so messages sharing a coalesce key run as separate turns afterwards. Confirmed in scratch. The patch does not address this. Pick: follow-up bean. It costs an extra turn, not a lost message.

## Acceptance (2026-12-22)

- `bb features features/turn/stored_replies.feature features/turn/parked_records.feature` is green with `@wip` removed from the 16 scenarios above and nothing else in those files changed.
- `bb ci` is green.
- Cut an isaac-agent release; isaac-jyih pins it.

feature-baseline: isaac-agent 1788c0a2a471348a7f1ef120f8de440cb46a721a
feature-blob: isaac-agent features/turn/stored_replies.feature 896bc0d9cfb389d78f7e202c9c49efcf5370bac1
feature-blob: isaac-agent features/turn/parked_records.feature 06af18f10fc63a2a3ed2017d7f9510f9c617c875
