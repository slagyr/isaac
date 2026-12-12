---
# isaac-vcmh
title: 'isaac-episodes: an unreadable recall index is reported and left alone, never replaced with an empty one'
status: in-progress
type: bug
priority: critical
tags:
    - episodes
    - recall
created_at: 2026-12-12T00:18:02Z
updated_at: 2026-12-12T00:19:27Z
---

Repo: **isaac-episodes** (`src/isaac/session/episodes/recall/index.clj`).

## Problem
An index that exists but can't be read is treated as absent and written over. On 2026-12-11 this wiped the recall index of the skiff deployment's busiest crew: about 5,400 rows, leaving only the newest segments. It was restored by hand from an export.

Two code paths do it:
- **`index-episode!`**, on every episode close.
  - `read-search-index` returns nil for an unreadable index.
  - `(when (and (seq needed) (nil? current)) (write-index! fs* root crew [] {}))` then writes an empty base index over it.
- **`index-crew!`** (`isaac episodes index` without `--rebuild`).
  - `read-index` returns `[]` for an unreadable index.
  - It then writes only the newly embedded rows.

How the index became unreadable that day: a newer build converted the index to the int8 format while the running server was still an older build. The older build couldn't read the int8 index, so its next episode close emptied it. A truncated or damaged `vectors.bin` would do the same.

A second problem showed up during the restore. `pack-words` computes `:df` as vocabulary × scenes (`(some #{term} tokens)` for every term against every scene). A `--rebuild` of about 5,000 scenes spends close to an hour there.

## Want
- **Absent and unreadable are different.**
  - No index files: create one, as today.
  - Index files present but unreadable (no meta, bad EDN, vector bytes not matching meta, unknown format): never write the base index or segments.
- **On an unreadable index:**
  - Log `:recall/index-unreadable` at `:error` with `:crew` and a short `:reason`.
  - `isaac episodes index` (no `--rebuild`) prints `cannot read the recall index for crew <crew>; rebuild it with isaac episodes index --crew <crew> --rebuild` to stderr and exits 1.
  - An episode close skips indexing that episode. Its scenes stay on disk for a later rebuild, and the turn is not affected.
- **`--rebuild` still replaces an unreadable index.**
- **`pack-words` computes `:df` in one pass over the scenes**, with identical results.

## Acceptance
- **Scenario:** `features/episodes/index.feature`, "an unreadable index is reported and left alone; --rebuild replaces it", passes with `@wip` removed.
- **Unit specs:**
  - `index-episode!` with an unreadable index writes nothing (index files byte-identical) and logs `:recall/index-unreadable`.
  - `index-episode!` with no index still creates one.
  - `pack-words` gives the same `:df` as the old implementation on a small input.
  - `write-index!` of 3,000 scenes × 50 tokens finishes in under 10 seconds on the JVM.
- `bb ci` green.
- Out of scope: version-stamping the format so old builds refuse newer files. With this fix such a mismatch becomes an error, not data loss. A follow-up can decide.

feature-baseline: isaac-episodes 9474100b76fc9395dd38b3507b5048225c4caafd
feature-blob: isaac-episodes features/episodes/index.feature ec966c3bb495fb1679a783de8b2c578d5ca938cc

## Landed on main (2026-12-11)

Unreadable base or published segment stops indexing before any write, logs the error, and gives the CLI a rebuild hint. Rebuild remains available. Lexical document frequency is accumulated once per scene. Verified with `bb ci` (green) and `bb bean-gate verify isaac-vcmh` (PASS on the squash commit).

main-sha: isaac-episodes a9c2b4c6f5aa2d6817284bac5e78dc4b63953193
