---
# isaac-35cq
title: A refused timer cancel is true of the turn record (timer-cancel-main-v4)
status: in-progress
type: bug
priority: normal
created_at: 2026-12-12T16:33:43Z
updated_at: 2026-12-12T16:34:33Z
---

- Repo: isaac-agent, GitHub `main`. The lab recorded the patch against
  `4c82ece158bc7b9fd0174405bdfde1fc4debb240`; `git apply --check` was re-run
  on `4c3b6f1` (main with the @wip scenarios) and exits 0.
- Class: real bug. Follows `experiments/timer-cancel-main-v3` and
  `experiments/timer-v3-review`.
- Patch: `/Users/zane/agents/zane-lab/experiments/timer-cancel-main-v4/timer-bean-v4.patch`, sha256
  `5c8beae236779a64167a2550f78fe162e25bc2147d5df332cd3bea19b6d7e896`.
- Acceptance scenarios are committed @wip in `features/tool/timers.feature`.
  Step definitions do not exist yet; the worker writes them and removes @wip.

## What is wrong

`cancel-tool` in `src/isaac/agent/tool/timer.clj` decides a timer is pending,
then writes `:finished`/`:cancelled` with an unconditional `update-turn!`.
The check and the write are not one transition. A worker that claims the
turn between them (`claim!` moves `:queued`/`:held`/`:waiting-session` to
`:running` under the turn-store lock) is overwritten: cancel reports success
and the timer still fires.

`experiments/timer-cancel-main-v3` fixed the overwrite and made the refusal
name the turn's state. Its `:finished` line is

```clojure
:finished (str "timer already fired (" (some-> (:outcome turn) name) ")")
```

`experiments/timer-v3-review` (learned, lead-verified 2026-12-11 05:36Z)
showed that line is false of four records:

- a nil outcome renders `timer already fired ()`, naming an outcome the
  record does not carry;
- `:error` (`turn/worker.clj:300`, admission failure after `claim!`, and
  `bridge/core.clj:428`) is reported as fired though the timer never ran;
- `:interrupted` (`bridge/resume.clj:156`) and `:failed`
  (`bridge/resume.clj:237`) are turns closed by a resume, not by firing.

The review also found the bean's six Gherkin scenarios and the spec's six
examples were not the same six, and that `builtin.clj:147` and
`handbook.md:210` describe cancel without naming any refusal state.

On isaac-agent main `4c82ece158bc7b9fd0174405bdfde1fc4debb240` the function
is still the unconditional write (lines 65-74).

## Fix

Cancel still goes through `transition-turn!` from the states `list-held`
reports, so exactly one of cancel and `claim!` wins the write. When the
write loses, the refusal names only what the record holds after the loss,
read back under the same session lock. `:ok` is the only outcome that means
the timer fired. `:cancelled` and `:dropped` name themselves. `:error`,
`:interrupted` and `:failed` are turns closed without firing, so the
message says the timer did not run and names the outcome. A finished record
with no outcome says so with no parentheses.

- `:running` -> `"timer already running"`
- `:finished` / `:ok` -> `"timer already fired"`
- `:finished` / `:cancelled` -> `"timer already cancelled"`
- `:finished` / `:dropped` -> `"timer already dropped"`
- `:finished` / `:error` -> `"timer did not run (error)"`
- `:finished` / `:interrupted` -> `"timer did not run (interrupted)"`
- `:finished` / `:failed` -> `"timer did not run (failed)"`
- `:finished` / nil -> `"timer already finished"`
- `:absorbed` -> `"timer already absorbed"`
- record gone between the snapshot and the write -> `"timer already gone"`
- any other state -> `"timer already <state>"`, naming the state

A handle that was never pending keeps `"timer handle not found"`.

The tool description (`builtin.clj`) and the handbook now name the refusal
states, so a caller reading either sees the same contract the code returns.

```clojure
(defn- refusal [turn]
  (case (:state turn)
    :running "timer already running"
    :finished (case (:outcome turn)
                :ok "timer already fired"
                :cancelled "timer already cancelled"
                :dropped "timer already dropped"
                nil "timer already finished"
                (str "timer did not run (" (name (:outcome turn)) ")"))
    :absorbed "timer already absorbed"
    nil "timer already gone"
    (str "timer already " (name (:state turn)))))

(def pending-states #{:queued :held :waiting-session})

(if (some (fn [turn] (= handle (:id turn))) (pending session))
  (if (queue/transition-turn! handle pending-states
                              {:state :finished :outcome :cancelled})
    {:result "Timer cancelled."}
    {:isError true :error (refusal (queue/read-held handle))})
  {:isError true :error "timer handle not found"})
```

## Scenario to spec mapping

Each acceptance scenario below is one `it` in
`spec/isaac/agent/tool/timer_spec.clj`, and each new `it` is one scenario.
The pre-existing examples (`persists a due turn`, `lists and cancels only
pending timers`, `refuses a second timer`) are not part of this bean's
acceptance and have no scenario.

| Scenario | spec example |
|---|---|
| a claim between the pending snapshot and the cancel write is refused | `does not cancel a timer claimed after the pending snapshot` |
| cancel of a running timer says it is running | `says a running timer is running` |
| cancel of a timer that fired says it fired | `says a timer that finished ok already fired` |
| cancel of a timer cancelled already says it was cancelled | `says a timer finished cancelled was already cancelled` |
| cancel of a dropped timer says it was dropped | `says a dropped timer was dropped` |
| cancel of a timer that ended in an error says it did not run | `says a timer finished in error did not run` |
| cancel of an interrupted timer says it did not run | `says an interrupted timer did not run` |
| cancel of a failed timer says it did not run | `says a failed timer did not run` |
| cancel of a finished timer with no outcome names no outcome | `names no outcome for a finished timer that recorded none` |
| cancel of an absorbed timer says it was absorbed | `says an absorbed timer was absorbed` |
| an unknown handle keeps the not-found message | `keeps the not-found message for a handle that was never pending` |

## Evidence

Recorded at measurement time; see `experiments/timer-cancel-main-v4/README.md`
Evidence for the numbers the runs actually printed.

## Acceptance

```gherkin
Feature: a refused timer cancel is true of the turn record

  Scenario: a claim between the pending snapshot and the cancel write is refused
    Given a queued timer turn for the session
    When cancel reads the pending snapshot and a worker claims that turn before the write
    Then cancel reports "timer already running"
    And the turn stays running

  Scenario: cancel of a running timer says it is running
    Given a timer turn the worker has claimed
    When the session cancels that timer
    Then cancel reports "timer already running"
    And the turn stays running

  Scenario: cancel of a timer that fired says it fired
    Given a timer turn that finished with outcome "ok"
    When the session cancels that timer
    Then cancel reports "timer already fired"

  Scenario: cancel of a timer cancelled already says it was cancelled
    Given a timer turn that finished with outcome "cancelled"
    When the session cancels that timer
    Then cancel reports "timer already cancelled"

  Scenario: cancel of a dropped timer says it was dropped
    Given a timer turn that finished with outcome "dropped"
    When the session cancels that timer
    Then cancel reports "timer already dropped"

  Scenario: cancel of a timer that ended in an error says it did not run
    Given a timer turn that finished with outcome "error"
    When the session cancels that timer
    Then cancel reports "timer did not run (error)"

  Scenario: cancel of an interrupted timer says it did not run
    Given a timer turn that finished with outcome "interrupted"
    When the session cancels that timer
    Then cancel reports "timer did not run (interrupted)"

  Scenario: cancel of a failed timer says it did not run
    Given a timer turn that finished with outcome "failed"
    When the session cancels that timer
    Then cancel reports "timer did not run (failed)"

  Scenario: cancel of a finished timer with no outcome names no outcome
    Given a timer turn that finished with no outcome
    When the session cancels that timer
    Then cancel reports "timer already finished"

  Scenario: cancel of an absorbed timer says it was absorbed
    Given a timer turn that was absorbed into the session's current turn
    When the session cancels that timer
    Then cancel reports "timer already absorbed"

  Scenario: an unknown handle keeps the not-found message
    Given no timer with handle "no-such-timer"
    When the session cancels "no-such-timer"
    Then cancel reports "timer handle not found"
```

## Patch

- Path: `experiments/timer-cancel-main-v4/timer-bean-v4.patch`
- SHA-256: `5c8beae236779a64167a2550f78fe162e25bc2147d5df332cd3bea19b6d7e896`
- Recorded at: 2026-12-11T05:38:49Z (`c9ab9f12…`, before the first spec run);
  regenerated 2026-12-11T05:40:33Z after the spec's scenario comment was
  moved onto its own line so `check.sh` can count it. The code and the
  assertions did not change.
- Base: isaac-agent `4c82ece158bc7b9fd0174405bdfde1fc4debb240` (main recorded
  at 2026-12-11T05:37:42Z, equals `git ls-remote origin refs/heads/main`)
- Apply: `git apply --check --whitespace=nowarn` exits 0 on a clean
  `4c82ece` (checked 2026-12-11T05:38:50Z); `git apply` applies strictly,
  no fuzz.

feature-baseline: isaac-agent 4c3b6f1e740fd74a00a6ca207f74193d72690a97
feature-blob: isaac-agent features/tool/timers.feature 7a91b697fc7d1f229c1141344b442503961d67d1 89,96,103,109,115,121,127,133,139,145,151

## Implementation and verification (2026-12-12)

Atomic pending-to-cancelled transition prevents overwriting a claimed turn. Refusal reads the turn record and distinguishes running, finished outcomes, absorbed, missing, and never-pending handles. Added eleven matching Gherkin steps and unit examples; updated the builtin tool description and handbook. `bb ci`: 2404 specs, 0 failures; 1061 feature examples, 0 failures, 1 pre-existing pending. `bb bean-gate verify isaac-35cq --dir isaac-agent=../isaac-agent-35cq-land`: PASS on squash commit.

## Landed on main (2026-12-12)

main-sha: isaac-agent 474fb3cec2806b9c6196d99dc6205816b7c2d12e
