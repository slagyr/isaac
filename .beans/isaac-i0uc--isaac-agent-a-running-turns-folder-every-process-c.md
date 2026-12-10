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

Done: isaac-agent `bean/isaac-i0uc` pushed at 0d31236: exclusive cross-process `.running` claims, pid/host filtering, boot prune, one-list CLI view, cancel signals only the local running owner. Agent `bb ci`: 2347 specs/5151 assertions and 1035 features/2588 assertions (one unrelated pending), green. isaac-lido `bean/isaac-i0uc` pushed at 63d5d18: fresh store agrees with Lido busy state on running fixture; `bb ci`: 196 specs/725 assertions, 105 features/290 assertions, 187 browser examples/516 assertions green. Focused Lido spec against agent worktree: 25/91 green. Next: harden stale cross-process claim/release races, add boot-prune and failure/suspend lifecycle assertions, ensure Lido spec exercises new agent rather than only its pinned agent in CI, then `bb bean-gate verify isaac-i0uc` and ungated handoff if exit 2. Resume from `src/isaac/agent/session/store/running.clj:50` and `spec/isaac/agent/bridge/resume_spec.clj:190`.
