---
# isaac-igxh
title: 'isaac-gmail pull mode never starts: module on-load skipped at boot and mode change doesn''t start/stop :gmail/pull'
status: draft
type: bug
priority: high
tags:
    - gmail
    - foundation
created_at: 2026-12-03T17:44:14Z
updated_at: 2026-12-03T17:44:14Z
---

## Symptom (zanebot, 2026-12-03)
`comms.gmail` is `:gmail/mode :pull` (assistantmicahmartin@gmail.com, crew zane). No mail is ever picked up. The log has no `:gmail/pull-*` event ever: no seed, no tick, no error.

## Evidence (logs, ~/.isaac/logs)
- 14:52Z: hot-add of isaac.comm.gmail 0.2.8 logged `:module/loaded isaac.comm.gmail`. Mode was still `:push`, so `pull/start!` correctly did nothing.
- 14:53Z: `comms/gmail.edn` changed to `:pull`. Config reloaded. Nothing called `pull/start!`; on-config-change does not start or stop pull.
- 15:03Z: server restart. No `:module/loaded` for **any** module. Same at every boot since 2026-11-16: `:module/loaded` shows up only on a hot add, never at boot.
- 17:43Z: touched `config/modules.edn` without changing it, as a workaround. `:config.reload/begin` → `:config/reloaded` at 17:43:24, then nothing: no `:module/loaded`, no pull. A reload with no change does not re-run on-load.
- `pull/start!` returns quietly when it can't start (wrong mode, no scheduler), so the failure leaves no trace in the log.

## Suspected cause (inference, not confirmed)
1. Boot: isaac-foundation lifecycle (`src/isaac/foundation/module/lifecycle.clj`, eager-load-module-index area, foundation 91c5a9b) calls the loader, but something before it filters out these modules, so their `Module/on-load` never runs at server start. Confirm whether this is specific to gmail or affects every module with on-load.
2. Mode change: gmail wires `pull/start!` only through `Module` on-load (isaac-u80t). A change to the `comms.gmail` slice should start or stop the `:gmail/pull` task. That belongs in the comm's Reconfigurable `on-config-change!`, or in the Service start/stop split from isaac-iiga.

## Acceptance (sketch, firm up once the cause is confirmed)
- [ ] Server boot with `gmail/mode :pull` logs `:module/loaded isaac.comm.gmail` and then `:gmail/pull-seeded` (or a tick) without any hot reload.
- [ ] Changing `gmail/mode` from `:push` to `:pull` at runtime schedules `:gmail/pull`. Changing `:pull` to `:push` cancels it.
- [ ] When `pull/start!` can't schedule the task in `:pull` mode, it logs warn with the reason.

Related: isaac-u80t (pull mode, completed), isaac-iiga (lifecycle split, draft epic), isaac-cgpt (Reconfigurable snapshot, draft).
