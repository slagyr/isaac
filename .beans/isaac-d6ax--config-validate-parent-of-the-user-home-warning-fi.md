---
# isaac-d6ax
title: 'config validate: ''parent of the user home'' warning fires for directories inside the home'
status: draft
type: bug
priority: low
created_at: 2026-12-13T17:32:33Z
updated_at: 2026-12-13T17:32:33Z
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
