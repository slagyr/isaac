---
# isaac-hogv
title: 'isaac-foreman: a resumed turn loses its worksite and can share a checkout with another worker'
status: draft
type: bug
tags:
    - foreman
created_at: 2026-12-06T23:07:46Z
updated_at: 2026-12-06T23:07:46Z
---

## Why

Resumed Foreman turns don't keep their worksite. After the 2026-12-06 22:46:39Z restart:
- isaac-sefp worked in agents/isaac/work-1 before, resumed into work-3.
- isaac-2k7h resumed into work-3 too and found the checkout on bean/isaac-sefp, with sefp's uncommitted following.feature edit and page_steps.clj.
- work-2 (mo8p's site) was left on bean/isaac-2k7h with stale uncommitted 2k7h work.

Two workers sharing one checkout can commit each other's files or trip the gate on a modified baselined feature.

## Root cause

Not confirmed. Likely: on resume, the isaac-worksites pool lease is re-acquired fresh instead of restored from the interrupted turn.

## Expected

A resumed turn gets back the worksite it held, or the pool releases it and the worker restarts clean in a free site.
