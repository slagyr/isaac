---
# isaac-y4gg
title: 'isaac-foundation: git-coord modules never get Module on-load at server boot (eager-load? needs :local/root)'
status: draft
type: bug
priority: normal
tags:
    - foundation
created_at: 2026-12-03T18:03:39Z
updated_at: 2026-12-03T18:03:39Z
---

## Finding (from isaac-igxh, 2026-12-03)
`lifecycle/eager-load?` (isaac-foundation 91c5a9b and origin/main 0491f90) runs `Module` on-load at boot only for platform ids, `:builtin?` manifests, or `:local/root` coords. `discovery.clj:216` passes `(:local/root coord)` as the entry's `:path`, so every `:git/url` module in `modules.edn` is activated lazily and its on-load **never runs at server boot**. On zanebot no module has logged `:module/loaded` at boot since 2026-11-16. It only shows up on a hot add (14:52Z: gchat, gmail, google).

## Open (why this stays draft)
- Is this intended (on-load = "first use") or a bug? isaac-iiga moves runtime work to Service start/stop. If on-load should be presence-only, the fix might be documentation plus an audit of modules that do runtime work in on-load.
- Why the 14:52Z hot add *did* load git-coord modules (add-libs path, `:module/add-libs-failed` logged) when boot doesn't.
- Audit: which deployed modules carry a non-default on-load that boot silently skips?

No scenarios yet. Do not dispatch.
