---
# isaac-d6ax
title: 'config validate: ''parent of the user home'' warning fires for directories inside the home'
status: completed
type: bug
priority: low
created_at: 2026-12-13T17:32:33Z
updated_at: 2026-12-13T17:55:06Z
---

Found 2026-12-13 (Zane, while adding the Tonotop crews; Micah asked for the bean).

## Symptom
`isaac config validate` warns, for a crew with `:tools {:directories {:allow ["/Users/zane/agents/tonotop"]}}`:

    :crew[:mcdodd].tools.directories - grants a parent of the user home (/Users/zane/agents/tonotop) — use :cwd for the session workspace

That directory is a CHILD of the home (/Users/zane), not a parent. Same warning fired for all four new crews (mcdodd, vlad, jane-kangaroo, wickersham). Harmless, but noisy and misleading: the config is narrower than the warning says.

## Suspected cause (unconfirmed)
isaac-agent/src/isaac/config/checks.clj ~L87-91: the third branch calls `(fs-bounds/path-inside? user-home directory)` and the canonical-path inequality. The sibling branch at L83 uses `(path-inside? root directory)` to mean 'directory is inside root', so with the same argument order L87 is true for any directory INSIDE home, i.e. it detects children, not parents. Likely the args are swapped (should test that user-home is inside directory). Worth confirming path-inside?'s argument order before fixing.

## Also noticed
Messages say 'use :role for the session workspace' in the source, but the printed text says ':cwd' — check which is current.

## Acceptance (to plan)
- A grant of a directory inside the home (e.g. ~/agents/tonotop) produces no broad-directory warning.
- A grant of a true parent of the home (e.g. /Users) still warns 'parent of the user home'.
- A grant of the home itself and of the Isaac root keep their existing warnings.
- Scenario/spec for each of the four cases.

## Root cause (confirmed 2026-12-13)
`isaac-agent/src/isaac/config/checks.clj`, `broad-directory-warning`, third branch: `fs-bounds/path-inside?` is `(path-inside? parent child)`. The branch calls `(path-inside? user-home directory)`, which is true when the directory is INSIDE the home, so it warns for children and never for a true parent. Fix: test `(path-inside? directory user-home)`, keeping the not-equal guard. Reproduced red on main ddfec82 by the two @wip scenarios.

## Scenarios (isaac-agent/features/config/cli.feature, @wip on main at ddfec82)
- inside the home (`/tmp/user/agents/work`): no "user home" warning.
- a true parent (`/tmp` with home `/tmp/user`): warns "parent of the user home".
- the home itself: still "entire user home" (unchanged guard, not @wip; passes today).
Add a unit case for each to `spec/isaac/config/checks_spec.clj`. Wording of the `:role`/`:cwd` token in the message is out of scope unless the existing spec already pins it.

Ungated otherwise: worker lands it when the gate is green.

feature-baseline: isaac-agent ddfec82b1440611fdaadb83cb82fce0b3a964e52
feature-blob: isaac-agent features/config/cli.feature 9267d727a49e2eda3c52d550cf98d59b485ec1b4 173,188

## Landed on main (2026-12-13)

main-sha: isaac-agent 93917cefc1381a96f877a7b548415ca4c19aeb80

Swapped the parent/child arguments of the home containment check. Added specs for child and parent; existing specs cover home and Isaac state root. Removed only the two bean-specific @wip tags. `bb ci` passed after rebase: 2420 specs, 1070 features (1 unrelated pending). Gate passed on the squash commit.
