---
# isaac-mqdl
title: 'Core seam: secret-ref + pending-approval abstraction'
status: in-progress
type: feature
priority: normal
created_at: 2026-12-18T23:12:16Z
updated_at: 2026-12-21T15:38:37Z
parent: isaac-9dqz
---

Isaac core exposes a pending-approval seam so a client can approve without the model in the path. Core relays only: no secrets, no grant policy, no proof checking.

## Scope (isaac-agent)
- New berth `:isaac.agent/approval-sources` in `resources/isaac-manifest.edn`: `{<id> {:factory sym}}`. The factory yields a source with three operations: pending (list of `{:id :summary}`), approve (id, proof string), deny (id). Approve answers approved or refused. Put the protocol in its own namespace (e.g. `isaac.agent.approval.source`) next to the registry. Do not put it in turn or tool code.
- CLI `isaac approvals` lists `<source>  <id>  <summary>` for every source. `isaac approvals approve <source> <id>` reads the proof from stdin and passes it through unchanged. `isaac approvals deny <source> <id>`. Unknown source: exit 1, `unknown approval source: <id>`. Refused: exit 1.
- Logs: `:approval/approved` (info), `:approval/refused` (warn), and `:approval/source-failed` (warn) when a source throws. Log the source and id only. Never log the proof or the summary.
- Fixture modules `modules/isaac.approvals.lockbox` (one pending req-7, approves only "stella-signed") and `modules/isaac.approvals.quicksand` (throws). Follow the pattern of `isaac.roster.almanac` and `isaac.roster.fog`.

## Acceptance
- The six `@wip` scenarios in isaac-agent `features/module/approval_extension.feature` pass with `@wip` removed. No other .feature changes.

## Leftovers
- **Secret-ref abstraction (dropped from this bean):** under the design the broker executes and the agent never holds a secret value, so core has no consumer for a secret reference type yet. Reopen when a core config value (e.g. a provider key) has to name a broker secret.
- **HTTP/ACP relay of approvals for Lido:** belongs to isaac-9el0. This bean ships the CLI only.
- **Agent-facing request/status tool:** the isaac-vault module (isaac-ajhc) owns it and talks to the broker socket. Not core.

feature-baseline: isaac-agent f72f44f102f9c30b5ef0721a47df549b2f45f151
feature-blob: isaac-agent features/module/approval_extension.feature 4a9498caf0618b83b90315f3cb6bde3d5be25287


## Implementation checkpoint

The approval source protocol, registry, local-only CLI, and fixture modules are on `isaac-agent` branch `bean/isaac-mqdl` (`73d3e11`). Approval specs and all six acceptance scenarios pass on Babashka and JVM; the bean gate passes. Full CI initially reproduced the same three date-sensitive dispatch quota failures as `origin/main`. The branch fixes their clock in the test harness only; all six dispatch quota scenarios now pass without changing feature text or production dispatch. Next: finish `bb ci` on the rebased branch, squash onto main, and rerun the gate on the squash.
