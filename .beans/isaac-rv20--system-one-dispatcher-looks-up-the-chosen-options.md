---
# isaac-rv20
title: System One dispatcher looks up the chosen option's probability with the wrong key type; every real dispatch is low-confidence
status: in-progress
type: bug
priority: high
created_at: 2026-12-09T22:41:34Z
updated_at: 2026-12-09T22:42:21Z
---

## What happens

After isaac-3v0u the System One dispatcher sends a valid request, but against a real endpoint every dispatch still falls back as `:low-confidence` with `:probability nil`.

`system-one-answer` (`bridge/dispatch.clj`) reads `(get-in answer [:probabilities (:choice answer)])`. Over real HTTP the response is parsed from JSON with keyword keys, so `:probabilities` is `{:sprint 0.97 ...}` while `:choice` is the string `"sprint"`. The lookup finds nothing.

The Grover stub hands back Clojure data it built itself, whose option keys happen to match, so the scenarios pass.

Checked 2026-12-09 by calling `system-one-answer` from main (69ff2f6) against a real decision model: four prompts, four `{:fallback :low-confidence :probability nil}`, each with a clear winner in the raw answer (0.89 to 0.98).

## Expected

- The chosen option's probability is found whichever key type the parsed response uses.
- The stub's System One answer is written to JSON and read back through the same parsing the HTTP client applies to a real response, so the dispatcher sees in scenarios exactly what it sees live.

## Scenarios

In isaac-agent, `features/bridge/dispatch_system_one.feature`. No scenario text changes and no step changes. The feature's description now states that the stub's answer travels as JSON. The first scenario is tagged @wip as the gate; with the stub round-tripping JSON, all six scenarios fail until the lookup is fixed.

## Acceptance

- [ ] The @wip scenario passes with the tag removed, and the other five scenarios in the file pass.
- [ ] The stub's System One answer goes through JSON and the HTTP client's parsing before the dispatcher reads it (a unit spec showing the keys the dispatcher receives is enough).
- [ ] A unit spec: an answer shaped as the HTTP client delivers it (keyword keys under `:probabilities`, string `:choice`) routes with the right probability.

## Notes

Follows isaac-3v0u. The planner will repeat the live check against a real decision model after this lands.

feature-baseline: isaac-agent cfcb7c8bd43c568b3391e8e49c3551bce516a887
feature-blob: isaac-agent features/bridge/dispatch_system_one.feature 68901bbb90543e6bd6966fd348b26c718a7bb910
