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

Done: implementation branches pushed: `isaac-agent:bean/isaac-ilfg` at 39395d8, `isaac-lido:bean/isaac-ilfg` at bd43ac3. Cancel stamps durable markers, cascades to children across crews, and polls markers in tool/exec loops for external CLI stops. CLI list and Lido busy read marker-backed running state. Specs cover cross-store CLI/direct child/parent-child cancel and crew/hail/cron. Agent full `bb spec`: 2225 examples / 0 failures / 4673 assertions. Focused `bb features features/bridge/cancel_aborts_work.feature features/session/cli.feature features/bridge/cancel.feature`: 45 / 0 / 137. Lido targeted specs 24 / 0 and busy feature 3 / 0 against local agent override. Agent lints pass. Gate exit 2 (ungated).
Next: full `bb features` is still running in background (`/tmp/ilfg-long-features.log`, `/tmp/ilfg-long-features.exit`) and currently shows four red progress markers; inspect completed failure report to distinguish ambient suite flakes from regressions, repair any product failures. Resume at `isaac-agent-isaac-ilfg/src/isaac/agent/session/cli.clj:338` and Lido at `isaac-lido-isaac-ilfg/src/isaac/lido/sessions.clj:155`. Do not repin downstream to bean branch; verifier repins after upstream landing.
