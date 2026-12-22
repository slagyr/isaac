---
# isaac-27hr
title: 'isaac-agent: queued-turn weather stack (reply persistence, orphan sweep 30 min, 8-day reply TTL, parked admission)'
status: in-progress
type: bug
priority: normal
created_at: 2026-12-21T15:25:59Z
updated_at: 2026-12-22T18:01:21Z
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

## Login wake and cancel (2026-12-22, Zane)

Open items 1 and 2 above are settled by the decisions here; item 3 (coalescing lost during a park) stays open and out of scope. **The hold on dispatch is lifted:** the "Hold dispatch" status above no longer applies, and no existing scenario needs an edit.

**Decisions (Micah, 2026-12-22)**

1. A fresh login wakes a turn parked on that provider. The woken turn runs first, then the messages waiting behind it. If the turn has since moved to another provider, a login on the old one doesn't wake it. A parked turn is never processed twice.
2. Cancelling a parked turn closes its record as `:cancelled`, and it is never woken or resumed. This is in this bean.

**`provider_wall_login.feature:26` passes unedited**, so it was not touched. The second message finds the login, runs the parked turn first, then reaches the provider itself. The parked turn uses up the scenario's one scripted reply, and the message gets Grover's default echo, so the scenario proves a reply but not the order. `parked_login.feature:67` proves the order.

**Patch.** `~/agents/zane-lab/experiments/weather-series-stack/agent-stack.rebased.diff` is updated in place: src, specs and the handbook chapter, no step definitions and no features. It applies to isaac-agent `5ca2e91`.

**Design**

- **The one claim is the session's in-flight reservation**, `store/mark-in-flight!`: an in-memory swap plus an exclusively created `sessions/.running/<id>.edn`, so it also holds across processes. On main the weather sweep and boot resume didn't take it. Now every path does: weather sweep, login wake, boot resume, queue tick, direct input. Each reads the marker again while holding it, so the loser of a race finds nothing to run.
- `store/claim-unparked!` reserves first and checks the marker second. The earlier patch checked first, so a turn parking in between could have its marker overwritten.
- **Noticing a login.** The marker's `:suspended-on` gains `:credential`, a SHA-256 of the provider's `auth.json` entry (never the token), and `:routed`, the provider the session resolved to. A login is a stored credential that differs from that digest; a logout is not one. This survives a restart, unlike the in-memory wall.
- **Moved** means the session's provider, resolved now, differs from `:routed`. Such a turn keeps its `retry-at` and resumes on the new provider.
- **Who wakes it.** The 10-second weather sweep, or the next message to that session. The second path matters for a CLI process, which runs no sweep. A message that finds others already waiting joins the queue behind them.
- **Cancel.** `cancel!` clears the marker, then closes the record. `isaac sessions cancel` closes the record itself and leaves the stamped marker for the sweep or the next boot to drop. If a cancel lands just as a turn parks, `process-record!` closes the record.
- **Shutdown is not a cancel.** `suspend!` now calls the new `interrupt!`. With `cancel!`, a restart during a weather resume would have closed the parked turn as cancelled.

**Known limits**

- A routine token refresh also changes the stored credential, so it wakes the turn too. If the wall still stands, the turn parks again. isaac-p6j0 already treats a refresh this way.
- With a model fallback chain, the turn parks on the last provider tried. Only a login there wakes it early; a login on the crew's first provider waits for `retry-at`.
- Turns parked before this release have no digest and wait for `retry-at`.
- If the process dies while a parked turn is running, the next boot resumes it, as today. "Never twice" covers live races, not a crash mid-turn.

**Scenarios** (10 new; the 16 baselined earlier are unchanged)

`features/turn/parked_login.feature`

| line | covers | on main |
|------|--------|---------|
| 41 | a login wakes the parked turn before `retry-at`; waiting input runs after it | fails |
| 67 | a message sent after the login runs the parked turn first, with no sweep | fails |
| 84 | that message doesn't overtake one already waiting | fails |
| 105 | guard: tokens rewritten unchanged wake nothing | passes |
| 121 | a turn moved to another provider isn't woken by the old one's login, only by its `retry-at` | fails |
| 145 | while the woken turn is running, a second sweep, a boot resume and a queue tick don't run it again | fails |

`features/turn/parked_cancel.feature`

| line | covers | on main |
|------|--------|---------|
| 26 | cancel closes the record as `:cancelled`, with no reply | fails |
| 38 | `isaac sessions cancel` does the same | fails |
| 52 | no login, retry time or boot brings it back | fails |
| 72 | guard: input waiting behind it runs next | passes |

**New step** (1, besides the stored-replies step above): `When the resume sweep starts at "<iso>"`. It starts the sweep without awaiting it, so a resumed turn can be held on the model while other paths try to run it. The existing sweep step blocks until the turn ends. The worker writes it in `spec/isaac/agent/session/session_steps.clj`: run `resume-sweep-runs-at` in a future and store it as `:turn-future`, so `the turn ends on session` awaits it.

**Spec-only**, in `spec/isaac/agent/drive/parked_wake_spec.clj` (15 examples): 50 rounds of racing sweeps and login wakes, the digest, logout, parks a login can't clear, a session model switch, a cancel landing mid-park or mid-resume, and shutdown during a resume.

**Results** (scratch, with both new steps written and `@wip` removed)

- Full `bb ci` on the final tree: exit 0. Specs 2521/0; features 1115/0, 1 pending (the rubberband compaction scenario, not from this bean). All 26 scenarios of this bean and all of main's ran in it.
- The 9 scenarios written first ran five times over with no flakes. The tenth, `parked_login:84`, was added later and has passed twice.
- Mutations each fail at least one scenario: no claim, no moved check, no login check, login always true, either cancel path leaving the record open, no wake from a new message.
- isaac-cron with its rebased patch, against this tree: its 10 scenarios plus the scratch one, 11/0. Its full suite was not run.
- Not tested: a real provider login, or two real processes racing for the claim. The races run in one process.

**isaac-jyih** needs no change. Its 10 scenarios pass against this tree. A scratch scenario with the held record `:finished` / `:cancelled` also passed: the next tick logs `:cron/held-settled` with outcome `:cancelled`, delivers nothing for the old run, doesn't mark the job failed, and fires. jyih has no scenario for that.

## Acceptance: login wake and cancel (2026-12-22)

- `bb features features/turn/parked_login.feature features/turn/parked_cancel.feature` is green with `@wip` removed from the 10 scenarios above and nothing else in those files changed.
- `bb features features/llm/provider_wall_login.feature` is green with that file unedited.
- `bb spec spec/isaac/agent/drive/parked_wake_spec.clj` is green.
- The handbook chapter says that a login wakes a parked turn and that a cancel closes its record (text is in the patch).

feature-baseline: isaac-agent 5ca2e918ca7437935a0328826e14396b14307d50
feature-blob: isaac-agent features/turn/stored_replies.feature 896bc0d9cfb389d78f7e202c9c49efcf5370bac1
feature-blob: isaac-agent features/turn/parked_records.feature 06af18f10fc63a2a3ed2017d7f9510f9c617c875
feature-blob: isaac-agent features/turn/parked_login.feature b404c84bd45ced5ac74dedb8d2f64eac856b743b
feature-blob: isaac-agent features/turn/parked_cancel.feature 1e5d9dfc6f141e66348d63456f9f532c201e3879


## Implementation verification (2026-12-22)

- Applied the planned source/spec/handbook patch to agent main at `5ca2e91`. Added both steps against the real worker/sweep. The four baselined features changed only by removing their 26 `@wip` tags; the existing provider-wall login feature is untouched.
- RED on unpatched source: resume 29/1, CLI 45/1, parked admission 3/3, weather resume 8/5; the worker, reply retention, orphan sweep and parked wake specs could not load because their new entry points were absent. The first patched `bb ci` went green (2521 unit examples; 1115 feature examples, one pre-existing pending). The focused acceptance run including provider-wall login passed 29 examples.
- Review found two additional cases in scope, reproduced before fixing: a boot continuation could run after a request already moved to `:held`, and boot could act on a stale retry time after weather re-parked the turn. Added regressions for both. The final focused parked-admission and parked-wake specs passed; the gate passed on the implementation branch. Coalescing during a park remains out of scope.


## Checkpoint (2026-12-22)

**Done:** All implementation and acceptance steps pushed to `isaac-agent` branch `bean/isaac-27hr` at `0b80afa`, including the 0.1.111 manifest bump. The gate and focused regressions are green. Final rebased `bb ci` has passed all 2523 unit examples; its feature phase is still running, not red.

**Next / resume:** Read the exit status in `work-1/27hr-landing-ci.exit` and the summary in `work-1/27hr-landing-ci.log`. On green, squash from the clean `work-1/isaac-agent-kleb` main worktree, run `bb bean-gate verify isaac-27hr --dir isaac-agent=../isaac-agent-kleb`, and push the release. If the stale retry regression turns red, resume at `src/isaac/agent/bridge/resume.clj:175` in `work-1/isaac-agent-27hr`.


## Landed on main (2026-12-22)

main-sha: isaac-agent 13093541037ffe578618cab422e15428af7e82b4

- Released as `v0.1.111`; the tag and `isaac-agent` main both resolve to this SHA. This is the release pin for `isaac-jyih`; no cron pin or running service was changed here.
- Final rebased `bb ci` exited 0: 2523 unit examples and 1115 feature examples, 0 failures, one pre-existing pending feature. The squash tree matched the tested branch and passed the bean gate before push. All 26 baselined scenarios are active.
