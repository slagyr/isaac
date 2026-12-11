---
# isaac-ijx8
title: 'isaac-handbook: one heading per handbook topic'
status: completed
type: bug
priority: normal
created_at: 2026-12-11T17:20:28Z
updated_at: 2026-12-11T17:25:57Z
---

Repo: **isaac-handbook**.

## Why

Reading a chapter prints two titles. The renderer puts `# <module-id>` above every chapter, and every real chapter already opens with its own `# <module-id> — …` title. A section has the same fault: the renderer's `## <module-id>#<slug> — <title>` line is followed by the section's own `## <title>`. The fixture chapters in the features have no title, so nothing caught it. Raised by Micah, 2026-12-11.

## Change

In `src/isaac/handbook/render.clj`:

- `chapter-topic`: when the chapter text (after comments are stripped) opens with a level-one heading, return the text as it is. Otherwise keep prepending `# <module-id>`.
- `section-topic`: keep the renderer's `## <module-id>#<slug> — <title>` line and drop the section's own heading line from the body. Nested `###` headings stay.

The table of contents is unchanged. Both doors (the `handbook__read` tool and `isaac handbook`) share this renderer.

## Scenarios

On main, in `features/headings.feature`: two are @wip and fail today; the third (a chapter with no title gets its module id) passes today and must keep passing. Remove @wip when all three pass.

## Acceptance

- `bb spec` and `bb features` pass.
- Unit specs in the render spec cover both branches of `chapter-topic`.

feature-baseline: isaac-handbook aa0e350a6720bbdc5b3d4bd90919b4e83edb8bd1
feature-blob: isaac-handbook features/headings.feature 81d154b2604caecb721b2e0e3ccc954d4912c68e


## Landed on main (2026-12-11)

main-sha: isaac-handbook ba2d947fab3108ba10781e4c615bca747d8472ae

Validated with `bb spec`, `bb features`, `bb ci`, and `bb bean-gate verify isaac-ijx8` (PASS on squash commit). Both chapter branches and section heading behavior covered in render spec.
