---
# isaac-jyih
title: 'isaac-cron: companion to the agent weather stack (deferred completion, pin bump)'
status: in-progress
type: bug
priority: normal
created_at: 2026-12-21T15:25:59Z
updated_at: 2026-12-22T21:52:46Z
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

## Rebased and planned (2026-12-22, Zane)

Status: scenarios are committed `@wip` and baselined below. Not dispatched. Still blocked by isaac-27hr: every scenario needs that agent release.

**Patch.** `~/agents/zane-lab/experiments/weather-series-stack/cron-stack.rebased.diff`, base isaac-cron `e3b0955` (main). It replaces `cron-stack.diff`, which no longer applies. The agent pin bump is not in it: bump isaac-agent and isaac-agent-spec in `bb.edn` and `deps.edn` from `4f448ff` to the isaac-27hr release.

**What changed in the rebase**

- `service.clj` conflicted with isaac-qcvp (degraded runs). `record-outcome!` now carries the degraded status, the `:cron/job-degraded` log and the attention notice, so they also apply to a held turn that settles on its live comm. `cfg` is threaded through for the notice. One new example covers it.
- A degraded run logs `:cron/job-degraded` and not `:cron/job-succeeded`.

**Results on the rebased tree** (against the patched isaac-agent checkout)

- RED (specs on main's src): `service_spec` doesn't load (no `state/update-job-state!`).
- GREEN: `service_spec` 62/0, `state_spec` 5/0.
- Scenarios, run in scratch: 10/0 on the patched tree; 10 of 10 fail on main.
- Main's own scenarios with the `@wip` file in place: 32/0.
- Full `bb ci`: config lint ok; specs 74/0; features 42/0 (main's 32 plus these 10). `bb ci` still exited 124: the JVM outlived the 60-second harness limit after every scenario had passed.

**Scenarios** (10), `features/deferred.feature`

| line | covers |
|------|--------|
| 29 | a tick on a busy session is deferred with its held id, not failed |
| 46 | the held turn's reply is delivered when the turn ends |
| 73 | a held turn that fails settles the job as failed |
| 93 | the next tick delivers a stored reply, then fires |
| 125 | delivered once across two ticks, then cleared from the record |
| 156 | a stored error settles as failed with its reason |
| 182 | the reply is found through `:resumed-by` |
| 215 | a tick is skipped while the held turn is queued |
| 241 | a tick is skipped while the held turn is running |
| 267 | the approved **no cap on a parked hold**: still held after three days |

**New steps**: none.

**Spec-only**

- The race where the held turn ends before dispatch returns, and the stale or second turn end.
- Pointer cycles, the four-hop limit and `:merged-into`.
- An unreadable `:last-run`.
- A degraded held turn: the queue-tick step can't make a tool server unavailable.

The example "skips a tick while the held turn is parked on weather for under 30 minutes" and the comment above it still describe the dropped cap. Reword them when landing.

**Open for Micah** (not frozen; the patch does none of these)

1. **In the default `:join` mode a deferred run's reply is still lost.** The running turn absorbs the cron prompt, so there is no separate reply. Nothing is delivered and the job stays `deferred` until its next tick. The `:46` and `:73` scenarios set `mid-turn-input :queue` for this reason. Confirmed in scratch. Pick: a cron prompt never joins a running turn; it waits for its own. That is an isaac-agent change, so a separate bean.
2. **A one-shot `:at` job deferred behind a busy session loses its reply.** The job leaves the config as soon as it fires, so the later settle finds no held id. From the code, the last run of a COUNT/UNTIL rule does the same. `:at` confirmed in scratch. Pick: remove a finite job only once its held turn settles.
3. **A stored reply doesn't record missing tool servers.** From the code: a degraded run settled from the record is marked `succeeded`. Pick: accept for now.
4. Cancelling a parked cron turn makes the job skip until a reboot: see isaac-27hr, open item 2. This one matters most with the cap gone.

## Acceptance (2026-12-22)

- `bb features features/deferred.feature` is green with `@wip` removed from the 10 scenarios above and nothing else in that file changed.
- `bb ci` is green against the released isaac-agent pin, with no `:local/root`. The JVM feature harness may exit 124 after every scenario has passed; record that if it happens.

feature-baseline: isaac-cron d25ffa50d2205b45cdf97fb83b2f88428a0abea0
feature-blob: isaac-cron features/deferred.feature 56465052aae3e58ff68ec245c8a7290a6e954154


## Landed on main (2026-12-22)

main-sha: isaac-cron bdb07e751ed1f9d2ab5974b5a991b01a8a26e720

- Applied and reviewed the rebased patch. Queued runs settle on the live completion channel or from the saved record on a later tick. Recurring ticks skip a queued, running, or weather-parked hold without an age cutoff. A recovered stored reply is queued for delivery and cleared from its record. Updated the cron handbook and removed only the ten `@wip` tags from the baselined feature.
- Pinned `isaac-agent` and `isaac-agent-spec` in `bb.edn` and `deps.edn` to `v0.1.111` (`13093541037ffe578618cab422e15428af7e82b4`), verified on agent `origin/main`. Acceptance ran against published Git dependencies, without local overrides.
- Before the patch, all ten baselined scenarios failed, and the new unit specs could not load without `state/update-job-state!`. Review also reproduced a lost update when a live completion and scheduler tick wrote different jobs concurrently. Serialized access to `cron.edn` within the process and added a regression.
- Focused features: 10 passed, 0 failures, 50 assertions. The default feature harness exited 124 after reporting those passes, due to the known JVM exit lag. The final rebased `ISAAC_TEST_TIMEOUT_MS=180000 bb ci` on Java 21 (the workflow settings) exited 0: 75 unit examples, 42 feature examples, 0 failures. The squash tree matched the tested tree and passed the bean gate before push.
- The open `:join`, finite-job and stored degraded-metadata limitations were left outside this bean. The upstream cancellation fix landed in `isaac-27hr`. No running service was changed.
