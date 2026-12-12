---
# isaac-ife8
title: 'isaac-lido: an expired sign-in sends the reader back to sign in, and Google sign-in renews after a reload'
status: in-progress
type: bug
priority: high
tags:
    - auth
    - lido
created_at: 2026-12-12T21:34:04Z
updated_at: 2026-12-12T21:35:12Z
---

Repo: **isaac-lido**.

## Why

A Google sign-in token lasts about an hour. On the skiff, a Lido tab whose token had expired kept its conversation on screen while every request was refused: the event stream retried `/lido/api/events` every ~30 s for hours with the same dead token, and the reader was never sent back to sign in. Separately, Lido only renews a Google sign-in if the person signed in during this page visit; after a reload it never does.

## Change

- **A refused event stream signs the page out.** `connect-stream!` in `src/isaac/lido/ui/app.cljs` treats 401/403 like `api!` does (apply `[:auth/rejected]`, forget the stored token) instead of retrying. Other failures keep the existing back-off. A retry uses the page's current token, not the one the stream was first opened with.
- **The refusal says why.** `[:auth/rejected]` keeps "That token was refused." for a pasted token. When the person was signed in through a sign-in method (the `:me` record's `:method` is not `"token"`), it says "Your sign-in has expired. Sign in again." The sign-in page then offers the methods as usual (Google's automatic sign-in may sign them straight back in).
- **Google sign-in renews after a reload too.** When the page starts with a stored Google token, it loads Google's script, initializes the client, and schedules the renewal it schedules after a fresh sign-in (a minute before the token's `exp`). A renewed credential replaces the stored token.

## Acceptance

- [ ] The scenario "a sign-in the server stops accepting sends the reader back to sign in, saying why" in `features/sign_in.feature` passes with `@wip` removed.
- [ ] `actions_spec.cljc` covers both refusal messages (pasted token vs sign-in method).
- [ ] The stream's 401/403 handling and the renewal-after-reload are in `app.cljs` as described (browser glue; no feature step reaches it, isaac-eijc is the draft for that).
- [ ] Existing Lido features pass unchanged.
- [ ] `bb ci` green.

feature-baseline: isaac-lido 63c21f8bddcfb58e9a75da2a40e1c4196a20240b
feature-blob: isaac-lido features/sign_in.feature 060e677785922c99f81c7bb2a84c3c376ae198bb 154

## Landed on main (2025-12-12)

main-sha: isaac-lido 2e1308379c161e66a65733532a1476a5a3e6042c

Implementation: rejected streams (401/403) sign out without retry; ordinary disconnects retain backoff and retry with the current token. Refusal message distinguishes signed-in methods from pasted tokens. Google credentials restored from storage initialize the client and schedule renewal; refreshed credentials replace the stored token. Added pure action and browser specs. `bb ci` green (220 browser examples, 0 failures); gate PASS on squash commit.
