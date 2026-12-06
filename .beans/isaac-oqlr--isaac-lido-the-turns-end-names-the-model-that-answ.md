---
# isaac-oqlr
title: 'isaac-lido: the turn''s end names the model that answered'
status: completed
type: feature
priority: normal
tags:
    - lido
    - dispatch
created_at: 2026-12-06T23:01:00Z
updated_at: 2026-12-06T23:07:27Z
parent: isaac-yet0
---

## Why

Micah, 2026-12-06: "Having visibility on which agent or which model handled the request is useful. It should be in the response somewhere, even if the UI doesn't show it." Since isaac-6bq0 the agent's turn result names the model that answered (`:model`) and, when the dispatcher ran, what it decided (`:dispatch`). Lido's `turn-end` event carries neither.

## Design

**Server.**
- Bump isaac-lido's isaac-agent dependency (and isaac-agent-spec) to the release that includes isaac-6bq0 (0.1.102 or later).
- The `turn-end` event gains, from the turn's result:
  - `"model"`: the model id that answered (`:model`), when present;
  - `"dispatch"`: `"routed"` when the dispatcher picked the model, or the fallback reason without the colon (`"unreadable"`, `"ineligible"`, `"timeout"`, `"error"`), only when the dispatcher ran;
  - `"reason"`: the dispatcher's reason, only when it routed.
  Flat keys, so the event stays a simple map.

**Page.** No visible change in the conversation. The reply's bubble gets a tooltip (`title`): "Answered by <model>", plus " · <reason>" when the dispatcher routed it. The page keeps the latest turn's model in its state (for a later widget or status line).

## Acceptance

- [ ] `isaac-lido` `features/messages.feature`: "the turn's end names the model that answered" and "a dispatched turn's end says the dispatcher picked the model and why" pass with `@wip` removed. The other features stay green.
- [ ] Specs cover the turn-end mapping: model only; routed with reason; each fallback reason; no dispatch keys when the dispatcher didn't run.
- [ ] `bb browser-spec` covers the reply tooltip, with and without a reason.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 609340d362e881ac078afe3ca7e5e73b6b00a6fc
feature-blob: isaac-lido features/messages.feature 72c0ae88a9a1094c55fb8ab9118e81e799e4496c

## Landed on main (2026-12-06)

main-sha: isaac-lido e8caa99cc333b6d7fa761d7dc8f86a3a046356ea

Turn-end publishes model and dispatch outcome; the page retains the latest model and gives the settled reply a tooltip. `bb ci` green: 93 specs, 30 feature examples, 76 browser specs; gate PASS on the squashed main commit.
