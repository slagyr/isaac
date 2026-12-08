---
# isaac-1pu6
title: 'isaac-agent: reading a session never invents its time or origin'
status: in-progress
type: bug
priority: normal
tags:
    - sessions
created_at: 2026-12-08T16:32:24Z
updated_at: 2026-12-08T16:32:58Z
---

## Why

2026-12-08: zanebot held 37 empty shell sessions (`{:id :name :crew}` only, from June to September; four were Zane's old ACP sessions). Reading a session fills a missing `:updated-at` with the time of the read and a missing `:origin` with `{:kind :cli}` (`isaac.agent.session.store.impl-common`, the conform-read step around line 694). Every read made those shells the newest sessions, so Lido's crew sidebar showed blank "New session" rows tagged CLI/ACP, all "just now", and crews out of order. The data was repaired by hand (backup `~/.isaac/backup-1208-shell-sessions.tgz` on zanebot); any new shell brings it back. `most-recent-session` sorts by the same field, so `--resume` can pick an empty shell. Micah approved this scope, including not inventing an origin.

## Design

- On read, a missing `:updated-at` becomes the session's `:created-at`; with neither, it stays absent (nil). Never the read time. Anything that sorts or compares by `:updated-at` (`most-recent-session`, `list-sessions` consumers, index rows) treats a missing time as the oldest.
- On read, a missing `:origin` stays absent instead of `{:kind :cli}`. Before removing the default, check every reader of `:origin` / `(:kind origin)` (autonomous-origin checks, bridge, comms, CLI listing, Lido) and make each handle nil; fix the caller rather than keep the made-up value. Session schema/conform must accept a missing origin.
- Writes are unchanged: new sessions still stamp `:created-at`/`:updated-at` and their origin.
- Handbook: one line under sessions: a session's update time comes from its writes, never from reading it.

## Acceptance

- [ ] `isaac-agent` `features/session/storage.feature` "a session stored without an update time takes its creation time, never the time it is read" passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: no `:updated-at` and no `:created-at` reads back without either (nil), and sorts oldest in `most-recent-session`; no `:origin` reads back without one; every caller found reading `:origin` handles nil (list them in the bean report).
- [ ] `bb ci` green on isaac-agent.

feature-baseline: isaac-agent 74e57e2f6473013aa49e7e1f59ff2f4cab12c81d
feature-blob: isaac-agent features/session/storage.feature 71b4c4a82a9351bd26ceaa85acb1851f387b1b75
