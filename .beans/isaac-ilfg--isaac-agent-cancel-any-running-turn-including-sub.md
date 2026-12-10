---
# isaac-ilfg
title: 'isaac-agent: cancel any running turn, including sub-agents and other crews'
status: in-progress
type: bug
priority: normal
created_at: 2026-12-10T04:31:54Z
updated_at: 2026-12-10T04:37:45Z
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

## Work checkpoint (2026-12-10)

Done: implementation branch `isaac-agent:bean/isaac-ilfg` pushed through e280f55. CLI cancel stamps durable markers and interrupts local hooks for parent/children across crews; CLI list uses durable markers; exec/tool registry poll externally stamped cancellation. Focused `bb spec` and `bb features features/session/cli.feature` green; `bb bean-gate verify isaac-ilfg` exited 2 (ungated).
Next: review cross-process store hydration and Lido busy behavior, add acceptance coverage where possible, then run full `bb ci` and hand off. Resume at `isaac-agent/src/isaac/agent/session/cli.clj:335` and `isaac-lido/src/isaac/lido/sessions.clj:139`.
