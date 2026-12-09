---
# isaac-3v0u
title: System One dispatcher does not speak the real System One wire format; every dispatch falls back
status: completed
type: bug
priority: high
created_at: 2026-12-09T22:23:14Z
updated_at: 2026-12-09T22:39:51Z
---

## What happens

The System One dispatcher (isaac-41bl, `bridge/dispatch.clj`, `question-set` and `system-one-answer`) passes its scenarios against the Grover stub but fails against a real System One endpoint. Checked on 2026-12-09 by sending Isaac's exact request to Ollama's `/v1/systemone` with a decision model.

Two faults:

1. **The request is rejected.** Isaac sends the `needs-tools` and `go-ahead` questions with `type: "yes-no"`. The endpoint answers HTTP 400: `question "needs-tools": type must be choice, noul, or score`. A yes/no question is type `noul`.
2. **The answer is misread.** Isaac expects each answer to carry `choice` and a single number `probability`. The real answer to a choice question is `{type, choice, probabilities: {<option>: <number>, ...}, confidence}`: a probability for every option. The answer to a `noul` question is `{type, noul: <number>}`: the probability of yes. With the real shape Isaac finds no `probability`, so every dispatch would fall back as `:low-confidence` even once fault 1 is fixed.

The stub (`llm/api/grover.clj`) hands back whatever the scenario queued, in the shape Isaac expects, so the scenarios could not catch either fault. The planner wrote those scenarios with the wrong shape.

## Expected

- Yes/no questions go out as type `noul`.
- A choice answer's probability is `probabilities[choice]`.
- A `noul` answer above 0.5 counts as yes for the tool and go-ahead guards.
- The Grover stub answers in the real shape, and rejects a question type that is not `choice`, `noul` or `score`, so a scenario fails where the real endpoint would.

## Scenarios

In isaac-agent, `features/bridge/dispatch_system_one.feature`:

| Scenario | State |
| --- | --- |
| a System One dispatcher picks the model from typed questions | @wip: now asserts the two yes/no questions go out as `noul` |
| a request that needs tools is not handed to a model tagged no-tools | @wip, new |
| the same request with no need for tools goes to the no-tools model | @wip, new |
| the other three scenarios | unchanged text; must pass against the stub's real answer shape |

## Steps

| Step | Change |
| --- | --- |
| **`the following System One answers are queued:`** | **Changed, approved by Micah 2026-12-09.** Columns are `question`, `choice`, `probability` and an optional `noul`. A choice row queues the option chosen and its probability. A noul row (blank `choice` and `probability`) queues the probability of yes. Tables without a `noul` column stay valid. |
| `the System One request matches:` | unchanged |

The Grover stub builds the real answer from the queued rows and the request it receives:

- choice question: `{type: "choice", choice, probabilities: {<every option in the request's criteria>: n}, confidence}`, the chosen option holding the queued probability and the other options sharing the rest;
- noul question: `{type: "noul", noul: n}`; a noul question with no queued row answers 0;
- a question whose type is not `choice`, `noul` or `score` is refused with the real endpoint's error (`question "<name>": type must be choice, noul, or score`), which the dispatcher treats like any provider error.

## Acceptance

- [ ] The three @wip scenarios in `features/bridge/dispatch_system_one.feature` pass with the tag removed.
- [ ] The other three scenarios in that file pass with the stub answering in the real shape described under Steps.
- [ ] The dispatcher reads a choice answer's probability as `probabilities[choice]`, and counts a `noul` answer above 0.5 as yes for the tool and go-ahead guards.
- [ ] The stub refuses an unknown question type as described under Steps (a unit spec is enough).

## Notes

Related: isaac-3oro (chat-model dispatcher sends effort to models that reject it), isaac-kw08 (CLI turns skip the dispatcher, so neither fault shows in a command-line rehearsal).

feature-baseline: isaac-agent e78819db276f905e30f0e45e8b7ffa729037eec7
feature-blob: isaac-agent features/bridge/dispatch_system_one.feature af8e6a00ba6876941c2a3f9cbbf08019a00e4bf0

## Implementation (2026-12-09)

System One questions use noul for yes/no; choice confidence is read from probabilities[choice], and noul > 0.5 protects no-tools routes. Grover rejects invalid question types, builds complete choice distributions from requested criteria, and supplies zero for unqueued noul answers. Three @wip tags removed. `bb ci` on rebased isaac-agent: 2208 specs / 1029 feature examples, zero failures (one pre-existing pending). `bb bean-gate verify isaac-3v0u --dir isaac-agent=../isaac-agent-3v0u-land`: PASS.

## Landed on main (2026-12-09)

main-sha: isaac-agent 69ff2f66f468862b4cc86134212eb8097c75488d
