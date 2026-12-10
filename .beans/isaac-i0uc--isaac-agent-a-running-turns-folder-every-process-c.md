---
# isaac-i0uc
title: 'isaac-agent: a running-turns folder every process can read'
status: in-progress
type: task
priority: normal
created_at: 2026-12-10T14:55:35Z
updated_at: 2026-12-10T15:26:52Z
blocked_by:
    - isaac-yk6s
---

Which turns are running must be answerable from any process, quickly. Today the in-process registry (`isaac.agent.session.store.spi/in-flight*`) is invisible to the CLI. isaac-ilfg made `running-turn?` also read each session's durable turn marker, which is correct but means a disk lookup per session.

## Wanted

1. **A running-turns folder:** `sessions/.running/`.
   - When a turn starts, its owner creates `sessions/.running/<session-id>.edn` (exclusive create) holding `{:session :crew :pid :host :started-at :turn-id}`.
   - When the turn ends, fails, is cancelled or is suspended, the owner deletes it.
   - One file per turn, so two processes starting turns can't overwrite each other; there's no shared file to read, modify and write.
2. **Reads use it.**
   - `running-turn?` checks its session's file.
   - `sessions list --in-flight` and the ✈️ badge come from one listing of `sessions/.running/`.
   - Lido's busy flag uses it.
3. **Stale entries.** At server boot, and in `sessions list`, an entry whose `:pid` is not alive on this host is treated as not running. Boot removes it, alongside the existing turn-marker resume.
   - Durable turn markers stay the source of truth for resume and cancel. The folder is the fast "what's running" view, kept in step at the same points the marker is written and cleared.
4. **Cancel uses it** to find the owner when it needs to signal, so it doesn't search.

## Acceptance

- Specs: a turn's start and end create and remove its file; failure, cancel and suspend remove it; a second process sees it.
- A spec: `sessions list --in-flight` over a 2,000-session fixture lists one folder and reads no per-session files.
- A spec: a dead `:pid` is not reported as running, and boot removes it.
- A spec: Lido `open-session` busy and the CLI agree on one fixture.
- `bb ci` passes in isaac-agent, and in isaac-lido if its busy path changes.

## Ungated

The specs are the contract, and verification is by reviewer.

## Order

Blocked by isaac-yk6s (same store code).

## Work checkpoint (2026-12-10)

Done: isaac-agent `bean/isaac-i0uc` at aee6a20 pushed. Cross-process `.running` directory with exclusive creates, pid filtering and pruning; store APIs and bulk CLI listing implemented. Focused store, sidecar, CLI and resume specs green. Next: full `bb ci` was red (2343 examples, 1 failure) in `spec/isaac/agent/session/cli_spec.clj:304`, child cancel hook fired twice in combined suite (focused CLI run green). Investigate cancellation fixture isolation at that line; then add Lido busy/CLI shared-fixture spec and wire Lido, verify cancellation owner lookup and boot prune, rerun full CI. Resume from `spec/isaac/agent/session/cli_spec.clj:304`.
