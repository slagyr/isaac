---
# isaac-ilfg
title: 'isaac-agent: cancel any running turn, including sub-agents and other crews'
status: completed
type: bug
priority: normal
created_at: 2026-12-10T04:31:54Z
updated_at: 2026-12-10T05:23:57Z
---

An operator can't stop a running turn unless it belongs to a top-level session in the default crew. Seen on 2026-12-10 while stopping a night of lab work.

## What happened

- `isaac sessions cancel <id>` answered "cannot cancel idle session: no turn is in progress" for turns that were plainly running: they were starting tool calls every few seconds. That held both from the local CLI and through the server's own `/cli`.
  - It refused nine sub-agent sessions that the default crew's orchestrator session had spawned.
  - It refused a non-default crew's ordinary session, with and without `--crew`.
  - Only the orchestrator session itself, in the default crew, could be cancelled.
- `isaac sessions list --in-flight` shows nothing from the CLI. The in-flight registry (`isaac.agent.session.store.spi/in-flight*`) is a process-local atom, so a separate CLI process never sees the server's turns. Through the server it is still empty for these turns, so they aren't being marked in flight at all, or are marked under another key or store.
- Cancelling a parent doesn't reach its children. The only way to stop the sub-agents was to ask the parent crew to call `subagent__cancel` on each one.
- A message sent to a busy session queues behind the running turn. A turn that loops (poll, relaunch, poll) can't be told to stop.

## Wanted

- `sessions cancel` stops any running turn: sub-agent turns, any crew's turns, and hail or cron turns. It decides "running" from the durable turn record or marker, not the process-local registry.
- `sessions list --in-flight` and Lido's busy flag agree with what is actually running, from any process.
- Cancelling a session cancels its sub-agents' turns too, or there is an explicit option to do that.
- An operator stop that interrupts a turn which is mid-tool-loop, not one that queues behind it.

## Notes

- Related: the episode worker's cancellation check (`isaac.agent.bridge.cancellation/cancelled?`, then `get-turn-marker`, then `locate-session`, then `scan-session-dirs`) scans every session folder on each poll. Locating sessions properly may fix both.

## Ungated

Dispatched without a feature baseline: the failure is about which process can see a running turn (local CLI, the server's `/cli`, sub-agent sessions, non-default crews), and isaac-agent's feature steps don't drive a second process or a sub-agent mid-turn. The worker adds specs for each case in Wanted, plus scenarios where the existing steps reach; verification is by reviewer.

## Implementation and verification handoff (2026-12-10)

Implementation branches: `isaac-agent:bean/isaac-ilfg` at eb6c6a1 (rebased on ba08774) and `isaac-lido:bean/isaac-ilfg` at bd43ac3. No branch SHA is pinned downstream: verifier lands agent first, then repins Lido to the landed main SHA.

- `sessions cancel` stamps the durable marker (also when called from another store/process), interrupts local hooks promptly, and cancels running child sessions across crews; direct child cancellation works. Tool/exec waits poll the marker for external stops without treating shutdown suspension as an operator stop.
- `sessions list --in-flight`/flight badge and Lido `open-session` busy flag read durable markers (excluding parked/suspended markers), not only local reservations. Local admission remains controlled by the existing in-process registry.
- Specs cover separate owner/CLI stores, cross-crew cron/hail/subagent turns, parent-child cascade, direct child cancel, indexed marker lookup, remote mid-tool/exec interruption, and Lido busy after a fresh read.
- Agent `bb spec`: 2225 examples, 0 failures, 4673 assertions. Agent full `bb features`: 1029 examples, 0 failures, 2571 assertions, 1 existing pending (215.5s). Focused cancel/suspend/CLI suite: 48/0/149; Lido targeted spec: 24/0/86 and `features/busy_on_open.feature`: 3/0/4 against local agent checkout. `bb config-bypass-lint`, `bb lint-cli-host`, diff checks clean. An earlier full feature run had four failures: three ack/router order-dependent failures reproduced on clean `origin/main`; the fourth suspend failure was repaired. Full rerun is green.

Gate: `bb bean-gate verify isaac-ilfg` exits 2 (`no feature-baseline`). Leave in-progress and mark unverified for reviewer. Resume in `isaac-agent/src/isaac/agent/session/cli.clj:338` or `isaac-lido/src/isaac/lido/sessions.clj:155` if verification finds a defect.



## Landed on main (2026-12-10)

main-sha: isaac-agent 4745943fce431b300723218c9e6628964cb9ee88
main-sha: isaac-lido 0a6c592e3b48246da2e0e78c0d507de853c126a6

Verified by perceptor@verify-isaac-ilfg: agent bb spec 2225/0/4673, bb features 1029/0/2571 (one existing pending); agent config-bypass-lint and lint-cli-host clean. Lido bb ci: specs 195/0/720, JVM features 105/0/290, browser specs 187/0/516; focused busy_on_open 3/0/4. Lido agent pins repointed to landed agent main sha before CI and squash. No feature files changed in either implementation diff.
