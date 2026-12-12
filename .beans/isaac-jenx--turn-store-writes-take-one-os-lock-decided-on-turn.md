---
# isaac-jenx
title: Turn-store writes take one OS lock decided on turns/ (cross-process-turn-lock-v6)
status: in-progress
type: bug
priority: normal
created_at: 2026-12-12T18:49:17Z
updated_at: 2026-12-12T18:50:51Z
---

- Repo: isaac-agent, GitHub `main`. The lab recorded the patch against
  `4c82ece158bc7b9fd0174405bdfde1fc4debb240`; `git apply --check` was re-run
  on `cccdf80` (main with the @wip scenarios) and exits 0.
- Class: real bug. Follows `experiments/cross-process-turn-lock-v6` and
  `experiments/xproc-v6-review` (no blockers).
- Patch: `/Users/zane/agents/zane-lab/experiments/cross-process-turn-lock-v6/xproc-v6.patch`, sha256 `0c50bf81f1236e0ffb0157497e5c9aafa42c9a36d3011197854007250258d796`.
- Acceptance scenarios are committed @wip in `features/turn/turn_store.feature`.
  Step definitions do not exist yet; the worker writes them and removes @wip.
  The 200-trial race is a standalone harness (`/Users/zane/agents/zane-lab/experiments/cross-process-turn-lock-v6/race.clj`); the worker
  builds the two-process steps, reusing it as the model.

## What is wrong

v5's `real-root?` decides the OS lock from the root directory's writability,
but the lock file lives in `turns/`. A root at mode 0555 with a writable
`turns/` makes the one-arity path (`queue/with-turn-lock`) skip the lock
while the two-arity path (`store/update-turn!`) takes it, so a write is lost.
Underneath: two processes can write the same turn record at once (a worker
claiming a timer while a cancel lands) and one overwrites the other.

## Fix

OS file lock on `turns/.store.lock`. `real-root?` looks at `root/turns`; a
`turns/` that does not exist yet qualifies when its nearest existing ancestor
is writable; one that exists and is not writable takes no lock and the write
fails with the filesystem's own error. Both arities call one predicate
(`os-lock?`). The v5 spec pinning `AccessDeniedException` is widened to also
accept `FileNotFoundException`. No new exception catch.

## Evidence (lab numbers; not re-run by the planner)

- 0555-root spec: v5 2 examples 2 failures (RED); v6 2 examples 0 failures.
- Race harness, 200 trials: plain main 199 races; v6 0.
- Focused specs 62 examples 0 failures; full `bb spec` 2376 examples 0 failures.
- Reviewer `xproc-v6-review`: no blockers.
- Planner re-check 2026-12-12: patch applies cleanly on current main; specs not re-run on the new base (store.clj moved since `4c82ece`).

## Scenario map

| Scenario | spec |
|---|---|
| both write paths take the OS lock (0555 root) | `store_xproc_roparent_spec` |
| two processes, one write survives | `store_xproc_roparent_spec` / `store_xproc_spec` |
| claim vs cancel, 200 trials | race harness |
| first write on a new root locks | `store_xproc_arity_spec` |
| non-writable `turns/` fails closed | `store_xproc_spec` (widened) |

feature-baseline: isaac-agent cccdf8001939465a2ae4e6444c35e326e4a5d292
feature-blob: isaac-agent features/turn/turn_store.feature 457533864fe5e64bfdf15bb6038804ed2778b2de 199,205,212,219,226

## Implementation and verification (2026-12-12)

- `turns/.store.lock` now serializes file-store writes across processes; both lock arities decide against `turns/`, and nested writes reuse their held lock.
- Added OS-process specs and five live feature scenarios, including 200 claim/cancel trials with complete persisted-record assertions. The race harness waits for both workers to exit before inspecting results.
- RED: read-only root spec had 2 failures on main. GREEN: `bb ci` before and after rebase: 2412 specs / 0 failures, 1066 feature examples / 0 failures (one pre-existing pending). `bb bean-gate verify isaac-jenx` PASS against the squashed commit.

## Landed on main (2026-12-12)

main-sha: isaac-agent 53be83d3277565edbe0d2cc495eae4945dece0b1
