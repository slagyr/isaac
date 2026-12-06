---
# isaac-qmry
title: 'isaac-agent: a crew chooses dispatch candidates by tag, or offers every model'
status: completed
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-06T21:04:47Z
updated_at: 2026-12-06T21:25:09Z
parent: isaac-yet0
---

## Why

Routing (isaac-yj4t) has each crew list its dispatch candidates by model id. On a host with many models that list is long, goes stale whenever a model is added, renamed or retired, and repeats across crews. Micah wants each model to say for itself whether the dispatcher may pick it.

Decisions (2026-12-06, Micah):
- The crew names its dispatcher model (as today, `:dispatch :dispatcher`).
- A crew can offer every model.
- Our host will tag the models the dispatcher may pick and have crews offer only the tagged ones.
- Model descriptions and tags are what the dispatcher reads to choose (already sent since yj4t).

## Design

**Config.** `:dispatch :candidates` takes one of:
- a vector of model ids (today);
- `{:tags [<tag> …]}`: every configured model whose `:tags` contains any of the listed tags;
- `:all`: every configured model.

The selection is resolved from the live config on each turn, so adding, retagging or removing a model takes effect on the next turn with no crew edit and no restart. Models are offered to the dispatcher in id order. The dispatcher model itself is a candidate only if the selection includes it.

**Eligibility.** The dispatcher's answer is eligible when it names a model in the resolved selection; anything else falls back with `:ineligible` (as today).

**Selection is empty.** If a tag selection matches no model, skip dispatch, log `:warn :dispatch/skipped` with `:reason :no-candidates`, and run the turn on the crew's model. (With `:ack true` the ack still runs, as with no candidates today.)

**Validation** (`isaac config validate` and the config checks):
- a vector: unchanged (each id must name a model);
- `{:tags …}`: tags must be keywords; warn (not reject) when no model carries any of them;
- `:all`: always valid;
- anything else: reject with a message listing the three forms.

**Handbook:** update the agent chapter's Dispatch section with the three forms and an example of tagging models (`:tags #{:routable}`) and offering them (`:candidates {:tags [:routable]}`).

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch_candidates.feature`: all three scenarios pass with `@wip` removed. The full suite stays green.
- [ ] Specs cover: resolving each form (vector, tags with any-of matching, `:all`); id ordering; a model added or retagged in config is picked up on the next turn; an empty tag selection skips dispatch with `:no-candidates`; validation of each form, including the warning for an unmatched tag and the rejection of an unknown form.
- [ ] The handbook's Dispatch section shows the three forms.
- [ ] `bb ci` green on isaac-agent.

feature-baseline: isaac-agent 33748d92c76fe5fb97f79338534760c89f2132be
feature-blob: isaac-agent features/bridge/dispatch_candidates.feature 4dcbef90ccf0e429a64c36a9992687243a7910ab


## Landed on main (2026-12-06)

main-sha: isaac-agent 47968ddb90e32d868aa1b8b9d5fe1e704ceeab67

Verification: bb ci (2155 specs, 996 features; 0 failures, 1 pre-existing pending), dispatch_candidates.feature (3 scenarios, 8 assertions), bean-gate PASS on squash commit.
