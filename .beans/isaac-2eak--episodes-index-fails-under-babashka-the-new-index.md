---
# isaac-2eak
title: 'episodes index fails under Babashka: the new index write uses a Java call the CLI may not make'
status: completed
type: bug
priority: high
created_at: 2026-12-10T22:39:15Z
updated_at: 2026-12-13T04:08:38Z
---

Repo: **isaac-episodes** (0.1.7, 95a06e7).

## Symptom

On a host whose `isaac` CLI runs on Babashka, `isaac episodes index --crew <crew>` embeds every scene (5 minutes for 638 scenes), then dies at the write with

    Method put on class java.nio.ByteBufferAsShortBufferL not allowed!

Nothing is written, so the embedding time is lost and the index stays in the old format. Seen on skiff, 2026-12-10, right after upgrading from 0.1.3-era episodes; the 0.1.6 note says a stale index needs exactly this command.

## Workaround used

The same command on the JVM works: `clojure -Sdeps "$(isaac modules deps --edn)" -M -m isaac.foundation.main --root <root> episodes index --crew <crew>` (638 new rows, 896 dropped).

## To decide

Either write the 16-bit vectors in a way Babashka allows (plain byte arithmetic into a ByteBuffer), or make `episodes index` a server-only command reached through `isaac remote`. Check the read path too: recall inside a one-shot `isaac prompt` runs on Babashka and reads the same file. Needs a scenario or spec that runs the index write under bb.

## Resolved (planner, 2026-12-12)

- The failing write is gone since 0.1.8 (isaac-ulmc): the index is written as one-byte vectors with no short-buffer call.
- What remained: reading an index an older release wrote (`:short-le`) still went through `asShortBuffer` + `get`, which Babashka on Linux refuses (checked on the skiff's bb 1.13.220; bb 1.13.231 on macOS allows it, so no feature run reproduces it).
- Fixed by hand on main, `isaac-episodes e4e8f11`: the 16-bit values are decoded by byte arithmetic. New unit spec for negative values; 266 specs and 107 feature examples green; the same expression run on the skiff's Babashka decodes correctly.
- No scenario: features run on the JVM and cannot show a Babashka restriction.

main-sha: isaac-episodes e4e8f11
