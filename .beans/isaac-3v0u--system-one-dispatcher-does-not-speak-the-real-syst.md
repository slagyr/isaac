---
# isaac-3v0u
title: System One dispatcher does not speak the real System One wire format; every dispatch falls back
status: draft
type: bug
priority: high
created_at: 2026-12-09T22:23:14Z
updated_at: 2026-12-09T22:23:14Z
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

## Acceptance

Draft: scenarios not written yet. They need the queued System One answers in the real shape, which changes what the step `the following System One answers are queued:` builds. That step change needs Micah's approval.

- [ ] One live check, run once by the verifier where a decision model is served: a dispatched turn logs `:dispatch/routed` with a probability.

## Notes

Related: isaac-3oro (chat-model dispatcher sends effort to models that reject it), isaac-kw08 (CLI turns skip the dispatcher, so neither fault shows in a command-line rehearsal).
