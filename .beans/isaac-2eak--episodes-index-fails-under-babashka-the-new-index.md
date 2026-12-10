---
# isaac-2eak
title: 'episodes index fails under Babashka: the new index write uses a Java call the CLI may not make'
status: draft
type: bug
priority: high
created_at: 2026-12-10T22:39:15Z
updated_at: 2026-12-10T22:39:15Z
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
