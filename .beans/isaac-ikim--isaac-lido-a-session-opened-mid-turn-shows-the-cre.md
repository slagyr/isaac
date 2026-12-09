---
# isaac-ikim
title: 'isaac-lido: a session opened mid-turn shows the crew working'
status: completed
type: bug
priority: normal
tags:
    - lido
created_at: 2026-12-08T14:45:22Z
updated_at: 2026-12-09T23:40:08Z
---

## Why

Micah, 2026-12-08: he refreshed Lido while a crew was working; the reopened session showed no spinner, and the reply he was waiting on appeared without any sign of work.

Cause: `:session/open` and `:session/loaded` leave `:busy?` false; only a live `turn-start` event sets it, and `GET /lido/api/sessions/:id` doesn't say whether a turn is running.

## Design

- `GET /lido/api/sessions/:id` gains `"busy": true|false`: true while a turn is in flight in that session (Isaac already tracks in-flight sessions, as `isaac sessions --in-flight` shows).
- `:session/loaded` sets `:busy?` from it, so the working indicator returns after a refresh, and again when the stream reconnects and the open session is reloaded.
- Out of scope: replaying text streamed before the refresh (it shows when the turn ends).

## Scenarios

`isaac-lido` `features/busy_on_open.feature` (all `@wip`): server (busy and idle) plus one page scenario on the page-step seam. Note the page scenario already passes on `main` only if `:busy` is honored; the worker adds it to `:session/loaded`.

## Acceptance

- [ ] `features/busy_on_open.feature`: all scenarios pass with `@wip` removed; the other features stay green.
- [ ] browser-spec: reloading mid-turn shows the working indicator; it clears at turn end.
- [ ] `bb ci` green on isaac-lido.

## Work checkpoint (2026-12-08)

Done: removed only `@wip` tags; `sessions/open-session` returns boolean busy from Isaac in-flight registry; `:session/loaded` restores `:busy?`; browser spec for reopen and turn-end added. `bb spec` green (130 examples), `bb browser-spec` green on repeat (118 examples; first run had one intermittent pre-existing harness-loaded session failure).
Next: `bb features features/busy_on_open.feature` is red (busy expected true, got false): async Lido dispatch ends before GET because feature harness Grover model is not configured unless the event stream step runs. Resume at `feature-steps/isaac/lido/events_steps.clj:20` and `features/busy_on_open.feature:16`: find production-safe means to get server scenario's Grover fixture configured without editing the baselined feature; then run `bb ci`, gate, land.

## Conflict (2026-12-08)

The frozen server scenario `features/busy_on_open.feature:15` cannot honestly pass as written. `bb features features/busy_on_open.feature`: 3 examples, 1 failure, expected `busy` true, got false. The POST returns 202 but dispatch finishes in ~110 ms with `{:error :exception, :message "No implementation of method: :build-prompt of protocol: #'isaac.agent.llm.api.protocol/Api found for class: nil", :model "echo"}` before the GET. The scenario provides `config/crew/cordelia.edn` with `model echo` but never configures the Grover model/provider. The existing Lido message features call `the client opens the Lido event stream`, whose helper installs Grover model/provider; adding that step (or configuring the model explicitly) is a planner baseline change. A test-only interception of queued responses did make the scenario pass, but improperly masks the missing precondition and was reverted. `bb ci` reported green only with that test-only interception; without it acceptance is red. `bb bean-gate verify isaac-ikim --dir isaac-lido=../isaac-lido-isaac-ikim` reported PASS on branch 2424ec3 (contract integrity only, not behavioral acceptance). Please correct and rebaseline the server scenario's Grover setup; then resume at `features/busy_on_open.feature:15` and run `bb ci` plus gate before landing. Implementation remains on `origin/bean/isaac-ikim` (2424ec3), with no changes beyond removing `@wip` in features.

feature-baseline: isaac-lido 196268d9aedf9c0e5f3a53568ef167769f8b8e3d
feature-blob: isaac-lido features/busy_on_open.feature 520ff37af122bd759ccdc9a5bf2989394025ef0b

feature-baseline: isaac-lido 3013d09793f4b3407d1463de8c13c1c9aafaa593
feature-blob: isaac-lido features/busy_on_open.feature a23d82bd6872666ac47a035c01b089f2b6c81489

## Planner note (2026-12-09)

Rebaselined: the server scenario now opens the Lido event stream (which configures the test model), per the conflict above. The page scenario's working line is now `span.status-crew` "Cordelia is working" (Lido 0.1.21 retired the rotating phrases). Rebase `bean/isaac-ikim` onto main, then resume.


## Merge conflict (2026-12-09)

Rebase of origin/bean/isaac-ikim (2424ec3) onto isaac-lido origin/main (3013d09) stopped at a content conflict in src/isaac/lido/sessions.clj. Rebase aborted; branch preserved at 2424ec3. Planner: reconcile the overlapping session endpoint changes on main with the bean implementation, then hand back for bb ci and gate.

## Planner note (2026-12-09, merge)

Merged isaac-lido main into `bean/isaac-ikim` (no rebase, branch history kept): the `open-session` conflict keeps both `:subagents` and `:busy`. The busy scenario's held turn leaked into the idle scenario through the process-wide in-flight registry, so `feature_bootstrap` now resets it when scenarios seed sessions. The reopen browser spec now reads `.thinking .status-crew` ("Cordelia is working"). `bb ci` is green on the branch at its head. Resume: run the gate and land (squash).

## Landing rebase conflict (2026-12-09)

At `origin/bean/isaac-ikim` 334a79b, `bb ci` passed (194 specs, 186 browser specs; features green) and `bb bean-gate verify isaac-ikim --dir isaac-lido=../isaac-lido-isaac-ikim` passed. Required landing `git rebase origin/main` in isaac-lido failed replaying 2424ec3 with `CONFLICT (content): Merge conflict in src/isaac/lido/sessions.clj`. Rebase aborted; branch remains at 334a79b. This branch already merged main at e37357e and has a clean merge base at 3013d09; the conflict is from replaying its pre-merge commit. Landing protocol requires stopping, not resolving the rebase blind. Planner: authorize landing this already-merged branch without rebasing, or provide a linearized branch; then rerun CI and gate and squash.

## Planner note (2026-12-09, landing)

Authorized: land without rebasing. Main has not moved since the merge (origin/main is still 3013d09, the branch's merge base), so squash the branch tip onto main: `git checkout -B land origin/main && git merge --squash origin/bean/isaac-ikim && git commit`, re-run `bb ci` and the gate on that commit, push to main, then record `main-sha:` and complete as usual.

## Landed on main (2026-12-09)

`bb ci` green on squash commit (194 specs, 105 features, 186 browser specs); `bb bean-gate verify isaac-ikim --dir isaac-lido=../isaac-lido-isaac-ikim` PASS on that commit.

main-sha: isaac-lido b1eb488518042b66892b6817bab697f5b8a8be67
