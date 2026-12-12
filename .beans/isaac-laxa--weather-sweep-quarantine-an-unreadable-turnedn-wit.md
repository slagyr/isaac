---
# isaac-laxa
title: 'Weather sweep: quarantine an unreadable turn.edn without deleting data (sweep-weather-fix-v5)'
status: in-progress
type: bug
priority: high
created_at: 2026-12-12T05:51:04Z
updated_at: 2026-12-12T05:52:46Z
---

- Repo: isaac-agent, GitHub `main`
  `91669e9aec93b9e795027f63f275ac3e35198041`.
- Class: real bug. Follows `experiments/sweep-weather-fix-v4` (learned) and
  `experiments/sweep-weather-v4-review` (unverified, its race demo printed
  `DEMO-FILL rounds 80 lost 74`).
- Patch: `/Users/zane/agents/zane-lab/experiments/sweep-weather-fix-v5/sweep-weather-v5.patch`, sha256
  `ca13a619d11ed72735556fec5d5a383c9bc43f3c9809ea1df3fa3d0d0e9ef019`,
  applies strictly on that SHA.

## What is wrong

v4 stopped the live weather sweep from aborting every ~10 s on one
unreadable `turn.edn`, and it stopped the quarantine from destroying an
earlier record. It did that by reserving the destination name with
`createNewFile`, an empty file, and deleting that reservation in
`drop-own-reservation!` when the move did not land. The delete checks the
file's length and then calls `File.delete`. Another process can fill the
file between those two steps, and `File.delete` removes a non-empty file,
so the cleanup deletes data it does not own. The review's race demo
printed `lost 74` of 80 rounds.

The same review found one of the bean's nine scenarios unmapped to any
spec: "drops its own empty reservation when the move does not land".

## The fix

The placeholder reservation is gone. There is no `createNewFile`, no
`reserved-names` atom, and no `drop-own-reservation!`.

On the real filesystem the move is a hard link: `Files/createLink` fails
atomically with `FileAlreadyExistsException` when the destination exists,
and otherwise the destination names the source's inode before the source
is unlinked with `Files/delete`. A taken name is retried with a fresh
unique name. `Files/move` is not used: without `REPLACE_EXISTING` it is
check-then-rename, and with `ATOMIC_MOVE` on POSIX it is `rename(2)`,
which replaces.

On the in-memory filesystem there are no inodes, so the move stays on
`fs/move`, and a destination that already exists is refused first.

When a hard link is impossible (cross-device, or a filesystem that does
not support links), the record is left where it is and the path is
remembered, so it is logged once and not retried. There is no fallback
that copies and deletes, and no fallback that deletes.

The only delete the quarantine adds is the source, and only after the
link of that same call returned. `release-running-claim!` still deletes
the running-turn claim, which is not a turn marker.

## Evidence

Against the v4 code on `91669e9`, the fill-race demo loses rounds. Against
this patch the same demo loses none over 80 rounds, a refused move leaves
the source untouched and creates no empty file, and the focused specs and
one full `bb spec` are green. The patch applies strictly on a clean
`91669e9`.

## Acceptance

```gherkin
Scenario: skips a turn.edn the reader rejects and still returns the readable one
  Given a readable turn.edn and a turn.edn the reader rejects
  When the markers are read
  Then only the readable one is returned
  And the unreadable one is logged once
  And its bytes have been renamed aside

Scenario: ends a turn whose marker the reader rejects instead of throwing
  Given a turn.edn the reader rejects
  When cancel is requested
  Then it returns {:ended :unreadable}
  And it does not throw
  And the marker has been renamed aside with its bytes unchanged

Scenario: keeps both records when two quarantines share one millisecond
  Given two quarantines of one path forced onto one destination name
  When both run
  Then both records survive byte for byte
  And nothing is deleted

Scenario: deletes nothing when the source has already vanished
  Given a quarantine whose source is already gone and a file at the destination
  When it runs
  Then the destination file is unchanged

Scenario: drops its own empty reservation when the move does not land
  Given a name this process reserved that is still empty
  And a move onto it that does not land
  When the quarantine runs
  Then the empty reservation is gone
  And a reservation another process has filled is left byte for byte

Scenario: quarantines a poisoned marker once and still resumes the readable one
  Given a readable parked turn and a turn.edn the reader rejects
  When the weather sweep runs twice
  Then the readable turn is resumed both times
  And the unreadable marker is logged once
  And its turn.edn has been renamed aside with its bytes unchanged

Scenario: releases the running-turn claim when it quarantines the marker
  Given a turn.edn the reader rejects whose session holds a running-turn claim
  When the weather sweep runs
  Then the claim is gone
  And the session is not running-turn?

Scenario: reports unreadable when the marker the reader rejects is moved aside
  Given a session whose turn.edn the reader rejects
  When the operator cancels it
  Then the CLI prints "unreadable <id>"
  And it does not print "cancelled <id>"

Scenario: sessions cancel on a marker the reader rejects reports unreadable
  Given a session whose turn.edn the reader rejects
  When isaac is run with "sessions cancel <id>"
  Then the exit code is 0
  And stdout contains "unreadable <id>"
  And stdout does not contain "cancelled <id>"
  And no turn marker exists for that session
```

The fifth scenario's name is kept so the acceptance still maps. v5
reserves nothing, so there is no empty file to drop: a name that already
holds bytes is refused, both files survive byte for byte, and no empty
file is created. That is what its spec asserts.

feature-baseline: isaac-agent 9cb9c4a7421165a446864e57f476282feb17aa13
feature-blob: isaac-agent features/session/cli.feature 6059f657bc54e65e33833de99ca7778031c54d63 400

## Work checkpoint (2026-12-12)

Done: claimed; isolated isaac-agent worktree on bean/isaac-laxa; applied reviewed v5 patch with only @wip removal from baselined feature. Added regression for retry/log-once when quarantine fails; fixed resumed subagent observer refs versus resolved observers (focused subagent scenario now green). Focused quarantine specs and new CLI feature pass.
Next: full `bb ci` red on timing-sensitive `sidecar_impl_spec.clj:244` (2393 examples, 1 failure; under-one-second 2000-session list assertion). Re-run `bb spec --focus spec/isaac/agent/session/store/sidecar_impl_spec.clj:244`, then full `bb ci`; inspect and resolve any remaining failures, gate and land. Resume at `spec/isaac/agent/session/store/sidecar_impl_spec.clj:244` and `src/isaac/agent/drive/weather.clj:143`.

## Landed on main (2026-12-12)

main-sha: isaac-agent 6674259ee2307d9d9164a9fcf9be14619597497f

Implementation: hard-link then unlink on real filesystem for no-clobber quarantine; unreadable marker handling isolates sweeps/cancel and releases running claim. Preserved observer refs across weather suspension and re-resolved them when resuming. Tests: `bb ci` green on rebased branch (2393 specs, 0 failures; 1050 features, 0 failures, 1 pre-existing pending); `bb bean-gate verify isaac-laxa --dir isaac-agent=../isaac-agent-kleb` PASS on main squash commit. The earlier under-one-second 2000-session perf spec failed twice in full CI and passed in isolation and final full CI; it is outside this change.
