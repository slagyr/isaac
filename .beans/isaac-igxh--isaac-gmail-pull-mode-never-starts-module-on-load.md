---
# isaac-igxh
title: 'isaac-gmail: the pull task belongs to the comm slot — start at boot, follow gmail/mode changes, stop at shutdown'
status: in-progress
type: bug
priority: high
tags:
    - gmail
created_at: 2026-12-03T17:44:14Z
updated_at: 2026-12-03T18:09:52Z
---

## Symptom (zanebot, 2026-12-03)
`comms.gmail` is `:gmail/mode :pull` (crew zane). No mail is ever picked up, and the log has no `:gmail/pull-*` event at all: no seed, no tick, no error.

## Root cause (confirmed from source, isaac-gmail 201b8d9, isaac-foundation 91c5a9b)
1. `isaac.comm.gmail.module` starts the pull task only from `Module` on-load (`pull/start!`). Foundation runs on-load only for **eager-load** modules: `lifecycle/eager-load?` requires a platform id, `:builtin?`, or a `:local/root` path (`discovery.clj:216` passes `(:local/root coord)` as `path`). A `:git/url` module such as `isaac.comm.gmail` is only *activated* at boot (`:module/activated`, 15:03Z), never *loaded*, so on-load never runs. It ran once at 14:52Z as part of the hot add. Touching `modules.edn`, and removing then re-adding the gmail entry (18:00Z), each reloaded config without a `:module/loaded`.
2. A `comms.gmail` slice change (push → pull, 14:53Z) fires the comm's `:lifecycle/started/stopped`, but nothing there touches the pull task.
3. `pull/start!` returns nil quietly when it cannot schedule, so nothing reaches the log.
4. The existing pull scenario passed anyway: the `the gmail scheduled tasks include:` step calls `pull/start!` itself before reading the scheduler.

## Fix
Follow isaac-discord's split (`service.clj`: comm slot register/update/unregister plus an `:isaac/component` started by server boot):
- The gmail comm's Reconfigurable on-load / on-config-change! / on-unload registers, updates, and unregisters its pull need. The server-started gmail component schedules or cancels `:gmail/pull`. A config reload alone on a non-running server schedules nothing.
- Drop `pull/start!`/`stop!` from `Module` on-load/on-unload. The module goes back to the plain factory (clean cutover, no fallback).
- When `:pull` cannot be scheduled, log `:warn :gmail/pull-not-started` with `:reason` (e.g. `:no-scheduler`).
- `the gmail scheduled tasks include:` / `are empty` become pure reads of the scenario scheduler. They must not call `pull/start!`.
- Handbook "Watch and delivery mode" troubleshooting: mode changes take effect on reload.

The foundation side (git-coord modules never get on-load at boot) is filed separately. This bean must not depend on it.

## Acceptance

- [ ] `isaac-gmail` `features/comm/gmail/pull.feature`: the five isaac-igxh scenarios pass with `@wip` removed. The other scenarios stay green.
- [ ] `bb ci` green on isaac-gmail.
- [ ] No `pull/start!` call from `isaac.comm.gmail.module` or from any Then step.

Related: isaac-u80t (pull mode, completed), isaac-iiga (lifecycle split epic), isaac-cgpt (Reconfigurable snapshot).

## Work checkpoint (2026-12-03)

Done: removed @wip, implemented Reconfigurable GmailComm registration and server-owned component; replaced Then scheduler steps with pure reads; added scenario boot/reload fixtures. Last run `bb features features/comm/gmail/pull.feature` red: 3 failures (push→pull reload has no task; pull→push reload leaves task; missing-scheduler warn absent). Recent fixture fix to preserve pre-reload config not yet tested. Next: rerun focused feature, fix reload and warning, update handbook, run bb ci and gate. Resume at `src/isaac/comm/gmail/pull.clj:102` and `feature-steps/isaac/comm/gmail/gmail_steps.clj:543`.

feature-baseline: isaac-gmail 97d772c9fca21a0745f70858d5bca9a296d54a79
feature-blob: isaac-gmail features/comm/gmail/pull.feature 85f96617848de5b3838128224bda3a0f66466982
