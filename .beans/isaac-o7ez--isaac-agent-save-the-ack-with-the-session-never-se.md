---
# isaac-o7ez
title: 'isaac-agent: save the ack with the session, never send it to the crew'
status: in-progress
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-07T00:11:58Z
updated_at: 2026-12-07T01:14:32Z
parent: isaac-yet0
---

## Why

The dispatcher's ack reaches the comm as a `dispatch/ack` bulletin and is only logged, so it vanishes from history: reopening a session in Lido shows the replies and tool calls but none of the acks. It was kept out of the transcript on purpose (isaac-drtb): the dispatcher wrote it, not the crew, and the transcript is what the crew reads as its own memory.

Decision (2026-12-06, Micah, "That's clever. I like it."): save the ack with the session, but never send it to the crew.

## Design

- When the ack is delivered (the same moment the `dispatch/ack` bulletin goes out), append a transcript entry `{:type "ack" :text <ack> :model <dispatcher model id>}` (plus the usual id/timestamp fields), placed after the turn's user message and before the crew's first assistant message. An ack that is not sent (the reply arrived within `:ack-delay-ms`) is not saved.
- The prompt builder skips `ack` entries: they never reach a model request, count toward no token estimate, and compaction ignores them (they may stay in the transcript across compaction, or be dropped with what they followed; never summarized).
- Anything that reads a session's messages for display can see them (`transcript` readers get the entry as-is). No change to the bulletin.
- Update the session/transcript schema for the new entry type.

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch_ack.feature`: "the ack is saved with the session but never sent to the crew" passes with `@wip` removed. The full suite stays green.
- [ ] Specs cover: ack entry written only when the ack is delivered; skipped by the prompt builder and token estimates; compaction neither summarizes nor chokes on ack entries.
- [ ] The handbook's Dispatch section says acks are saved with the session but never sent to the crew.
- [ ] `bb ci` green on isaac-agent.

## Exceptions

The existing scenario "the ack reaches the comm before the reply" in `features/bridge/dispatch_ack.feature` may add an `ack` row to its `session "harbor" has transcript matching:` table (between the user and assistant rows), since rows match by position. No other existing scenario may change.

feature-baseline: isaac-agent 301796c6cf06510d0a6d1da2a1d77316d279c092
feature-blob: isaac-agent features/bridge/dispatch_ack.feature 365b8c43bd04e7162d024f4465e0ab12dbc2a9ff

## Gate conflict (2026-12-07)

Implementation committed on `isaac-agent` `bean/isaac-o7ez` at `e5caf36`; `bb ci` green (2171 specs, 999 features; 1 pre-existing pending). Both dispatch-ack scenarios pass. `bb bean-gate verify isaac-o7ez --dir isaac-agent=../isaac-agent-isaac-o7ez` exited 1:

```
isaac-o7ez bean-gate: FAIL (2) — isaac-agent @ HEAD e5caf36 (branch bean/isaac-o7ez)
  FAIL isaac-agent features/bridge/dispatch_ack.feature: baselined block "Scenario: the ack reaches the comm before the reply" (baseline line 26) was changed
      + | ack     |              |                                     |
  FAIL isaac-agent features/bridge/dispatch_ack.feature: worker diff 301796c..e5caf36 changes the feature beyond @wip removal
      +       | ack     |              |                                     |
```

The row is explicitly permitted by `## Exceptions`, but the gate does not honor that exception. Reverting the row makes the existing positional transcript scenario fail when an ack is saved. Planner must update the existing scenario on module main and re-baseline (or fix the gate to honor the explicit exception), then dispatch again. No worker-owned contract/baseline edits made.

feature-baseline: isaac-agent 91d68d12e4909737fea3b226c8e8c493b15c42c0
feature-blob: isaac-agent features/bridge/dispatch_ack.feature 2bf09388bf4eb97cd6a8a9bd1410982403455b20

## Planner note (2026-12-07)

Re-baselined. The gate doesn't honor `## Exceptions` on a gated bean, so the planner made the edit on main (isaac-agent 7025c94): "the ack reaches the comm before the reply" now expects the `ack` row, and is `@wip` (91d68d1) until this bean lands. Both scenarios in `dispatch_ack.feature` are now this bean's: remove `@wip` from both. Keep the implementation already on `bean/isaac-o7ez` (e5caf36); rebase it onto main and drop its own edit to that scenario's table.

## Landed on main (2026-12-07)

Reapplied the existing implementation on the planner's new baseline; removed `@wip` from both dispatch-ack scenarios without editing their contract. `bb ci`: 2171 specs, 999 features, 0 failures (1 pre-existing pending). `bb bean-gate verify isaac-o7ez --dir isaac-agent=../isaac-agent-kleb`: PASS on the squash commit.

main-sha: isaac-agent 719afafb3c5337eff2a6e9587b6f60c5a0ae0ebd
