---
# isaac-qiva
title: 'isaac-agent: land turn-writer safety, slug turn markers, dispatch-ack race fix and advisory delivery; bump foundation pin'
status: completed
type: bug
priority: normal
tags:
    - agent
created_at: 2026-12-10T04:46:22Z
updated_at: 2026-12-10T14:19:12Z
blocked_by:
    - isaac-rbwy
---

## Problem

Deployed isaac-agent `0b8130f26ced8860b2f93228adddea35dc741200` stores sessions under a slug but writes the weather-sweep turn marker under the display name. The lookup misses, no `turn.edn` is written, and a parked subagent turn is never resumed. The same tree swallows bulletin and final-delivery errors, drops resumed child cycle counts, logs raw exception messages, loses an ack to a cancellation race in dispatch (`bridge/dispatch_ack.feature:60` fails 7/40 on pristine 0b8130f, 0/40 patched), and lets child-turn writers race a claim.

## Change

Apply `experiments/turn-writer-cas/landing-v9.patch` from the lab repo (`~/agents/zane-lab`) alone on `0b8130f`. SHA-256 `8dd9fabc07f18ada0b635bf991494f7475c0b8bba396e4a1d14e524e7c9160d9`. Do not replay the eighteen folded inputs (several do not apply to the bare base); order and input hashes are in `experiments/turn-writer-cas/LANDING.md`. If main has moved past 0b8130f, rebase and re-run; the patch is not guaranteed to apply to newer main.

Then bump the isaac-foundation pin to the SHA that the foundation bean lands, and re-run the agent suites.

## Depends on

The foundation bean (scoped exception logging). Pin bump happens after its SHA exists.

## Acceptance

- `git apply --check` then `git apply` on clean `0b8130f` succeeds, no fuzz.
- `bb spec` and `bb features` exit 0.
- A named session (`Quiet Llama`) gets a durable turn marker under `quiet-llama`, and the sweep re-drives the original handle.
- A structured refusal 403 is `:reason :refused` and is not retried; a plain 403 stays `:auth`.
- Cancel between a claim and a child write does not deliver twice and does not resurrect a cancelled replacement.
- `bridge/dispatch_ack.feature` stress (40 runs) shows no `:60` failures.

## Evidence (the lab worker's reports, not verified by the planner)

`experiments/turn-writer-cas/README.md` (spec 2299/0, features 1028/0, flagged-ours=0), `experiments/landing-v9-review/README.md` (no blockers, prior 12 findings fixed), `experiments/agent-rebase-features/README.md` (A1-A8 on 0b8130f: features 1024/0, :60 stress 0/40 vs 7/40 pristine), `experiments/weather-sweep-trace/README.md`, `experiments/session-slug-audit/README.md`.

## Not covered

- `src/isaac/agent/tool/timer.clj:65-74` cancel-tool can report a timer cancelled and still let it fire once. No child delivery is lost or doubled. Follow-up: `experiments/landing-v10-timer` (in progress at last report).
- The pick-A reply leak (injection-reply-sink-seq failed; neither artifact touches it).
- The 2026-12-09 Grok 403s: historical cause unknown (bodies were never logged); the refusal classifier only covers future ones.

feature-baseline: isaac-agent 4745943fce431b300723218c9e6628964cb9ee88
feature-blob: isaac-agent features/session/turn_safety.feature 679c465a94dcfe3e72d34c5f520096248c9fddb2

## Worker checkpoint (2026-12-10)

Done: verified landing-v9.patch SHA-256 and clean `git apply --check`/`git apply` on isolated 0b8130f; ported its two rejected hunks onto agent 4745943, bumped all foundation pins to 8658ba9, removed duplicate bulletin feature, and removed only @wip from the baselined feature. Branch `bean/isaac-qiva` at d7d41ca is pushed. `bb spec`: 2323 examples, 0 failures. Focused store/registry specs: 101/0. Gate initially failed because the patch edited two unbaselined features; both have since been restored to origin/main locally.

Red: `bb features` 1038 examples, 3 failures (CLI host_embed:23 and turn_safety:49, :73), 4 pending (three turn_safety undefined steps). Focused host_embed reproduces; tracing under native Babashka exposed `MissingReflectionRegistrationError` from the embedded prompt before any turn is driven. `bb features features/session/turn_safety.feature` is 6 examples, 2 failures, 3 pending. Next: isolate/fix native host_embed regression from foundation 8658ba9; wire turn_safety steps and fixture accurately (default Grover setup has 32768-token model, bulletin needs 200); check gate, run spec/features and 40 dispatch-ack runs. Resume at `spec/isaac/agent/session/session_steps.clj:1007` (embedded host CLI trace), then `features/session/turn_safety.feature:33` and `src/isaac/agent/drive/dispatch.clj:111` (structured 403 log). Do not land with red suites or pending scenarios.

## Held (awaiting planner, 2026-12-10)

The frozen feature contract cannot honestly pass as written. Gate PASS checks text integrity, not semantics; `bb features features/session/turn_safety.feature` runs 6 scenarios with 2 failures and 3 pending. `features/session/turn_safety.feature:35-52` requires compaction and a reply `The report` but its sole Background is `default Grover setup` (echo model has 32768 context-window). The 165-token session cannot trigger compaction: diagnostic events show the first scripted response `Short summary` is the final reply, and `:session/compaction-check` reports gauge 170 / context-window 32768. A 200-token model fixture must be added by the planner, as in `features/session/compaction_requests.feature:15-27`; inventing a feature-specific setup hidden in steps would fake the contract. `features/session/turn_safety.feature:65,75` expects log event `:llm/call-failed` with `:reason`, which does not exist anywhere in product code (the actual event is `:chat/error`, and a plain 403's :auth classification is logged as `:chat/provider-auth-rejected` with no :reason). This needs planner clarification/rebaseline: either amend the expected log event/fields to product behavior, or explicitly specify new logging behavior in the bean; preserving the refusal distinction without unsafe message logging is already covered by provider-wall specs. Three further acceptance steps are undefined (`:33`, `:63`, `:83`), but are implementable once the contract is corrected. Additional feature check: native `host_embed.feature:23` regression from foundation pin 8658ba9 was fixed on branch at 1a00d66; focused 2/0, CLI prompt spec 37/0. Restored two unbaselined patch features; `bb bean-gate verify isaac-qiva --dir isaac-agent=../isaac-agent-qiva` now exits 0 at 1a00d66, but red acceptance forbids landing. Agent branch and status remain in-progress. Resume at `features/session/turn_safety.feature:35` once the planner amends/rebaselines the contract; then implement remaining steps in `spec/isaac/agent/session/session_steps.clj:2244` and rerun suites and gate.

feature-baseline: isaac-agent d76d0cbaf971a44cd8e02f1cb083f10ca1a99e03
feature-blob: isaac-agent features/session/turn_safety.feature c8f2f261aad6eabce7aa1e9253cb1e3d09d35589

## Worker checkpoint (2026-12-10, resumed after rebaseline)

Done: planner rebaselined corrected `turn_safety.feature` on d76d0cb; resumed agent branch on top of it, implemented all six scenarios and added Grover 403 error-code fixture plus original resume delivery handle propagation. Pushed `bean/isaac-qiva` at a525a56. `bb spec`: 2324 examples, 0 failures; `bb features`: 1035 examples, 0 failures, 1 unrelated pending in `session/compaction_mid_turn.feature`; targeted `turn_safety.feature`: 6/0, 17 assertions, no pending. `bb bean-gate verify isaac-qiva --dir isaac-agent=../isaac-agent-qiva`: PASS (exit 0). All foundation pins point to landed main 8658ba9.

Next: run 40 repetitions of `bb features features/bridge/dispatch_ack.feature:60`, inspect the first failure if any, then rebase onto current agent main, run `bb ci`, rerun gate and squash-land on main. Resume at `features/bridge/dispatch_ack.feature:60` and `spec/isaac/agent/session/session_steps.clj:2270`. The earlier Held note was answered by planner rebaseline and is no longer blocking.

## Landing conflict (2026-12-10)

Acceptance green on `bean/isaac-qiva` a525a56: `bb ci` exits 0 (2324 specs, 1035 features with 1 unrelated pending), `bb bean-gate verify isaac-qiva --dir isaac-agent=../isaac-agent-qiva` exits 0, 40/40 `bb features features/bridge/dispatch_ack.feature:60` pass. During landing, agent `origin/main` advanced from d76d0cb to 39105608 (isaac-csq1). Squash into isolated `isaac-agent-qiva-land` from new main conflicted in `src/isaac/agent/session/store/memory.clj` at `get-turn-marker` / new `get-cancellation-marker` adjacent to qiva's session-id normalization. Aborted/reset landing worktree to origin/main; bean branch remains intact and pushed. Planner must resolve overlap/authorize integration per landing conflict protocol; no main push, no completion. Resume at `src/isaac/agent/session/store/memory.clj:526` after planner's decision.

## Landed on main (2026-12-10)

Resolved the planner-authorized csq1 overlap: both memory marker reads normalize the session slug, and the index-only sidecar cancellation poll now uses the slug. Added regression specs for named-session cancellation lookup in both stores. Rebasing on agent main a40edf4 passed `bb ci` (2332 specs, 1035 features, 0 failures; one unrelated pending); prior 40/40 dispatch-ack stress remains green. Gate passed against the squash commit.

main-sha: isaac-agent b7289a1050bc9efbc90c424591b5890177042eeb
