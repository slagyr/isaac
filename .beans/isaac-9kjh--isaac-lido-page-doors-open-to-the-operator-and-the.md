---
# isaac-9kjh
title: 'isaac-lido: page doors open to the operator, and the page signs in with a token'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-05T21:01:38Z
updated_at: 2026-12-05T21:58:37Z
blocked_by:
    - isaac-tg7n
---

## Why

Lido's page can't load on a host with auth turned on: every `/lido` route requires the `:lido` scope, and a browser opening the page sends no credential. isaac-http's operator-opened public routes (isaac-tg7n) fix the first half. This bean, the first of Lido's chat slices, makes the page shell and scripts public and adds a sign-in step so the page can call `/lido/api` with a token.

Decision (2026-12-05, Micah): sign-in by pasting a token minted with the `:lido` scope; the page keeps it in browser storage. Proper login (OIDC or passkeys) is a later concern.

## Design

**Server (`resources/isaac-manifest.edn`):**
- `GET /lido`, `/lido/public/*`, `/lido/ui/*` and `/lido/widget/*` declare `:public true` and keep `:scope :lido`.
- `/lido/api/*` routes do not declare `:public`. The API is never public.
- Repin isaac-http in `deps.edn` (every alias) to the isaac-http main commit that landed isaac-tg7n, keeping foundation and agent pins coherent with isaac-http's.

**Page (`src/isaac/lido/ui/`):**
- State gains `:token`. Actions (pure, in `actions.cljc`): `:token/draft` (typing in the sign-in field), `:sign-in/submit` (keeps the drafted token), `:sign-out` (clears it), `:auth/rejected` (clears it and records a message).
- `views.cljc`: with no token, the page shows a sign-in form: one password-type field labelled "Token", a "Sign in" button, a line saying how to mint one (`isaac http auth mint <name> --scopes lido`), and the rejection message if there is one. With a token, the normal page plus a "Sign out" control.
- `app.cljs`: reads the token from `localStorage` (key `isaac.lido/token`) at mount and writes or removes it on sign-in and sign-out. Every storage access is wrapped in try/catch; with storage unavailable the page still works for the visit.
- Every `/lido/api` fetch sends `Authorization: Bearer <token>`. A 401 or 403 dispatches `:auth/rejected` ("That token was refused."), which returns the page to sign-in. Widgets load after sign-in, not before.

**Handbook (`resources/isaac/lido/handbook.md`):**
- The doors table says which routes are public-eligible and which need `:lido`.
- "How to change it": open the page with `config set` on `http.public` (the four paths), mint a token, and sign in on the page.
- Replace the 401/403 troubleshooting entry: a 401 on `/lido` means the operator hasn't listed it in `http.public`; "That token was refused" means the token lacks `:lido` or was revoked.

## Acceptance

- [ ] `isaac-lido` `features/doors.feature`: both scenarios pass with `@wip` removed. `features/lido.feature` stays green.
- [ ] `bb spec` covers the new actions and the sign-in view (pure `.cljc` specs).
- [ ] `bb browser-spec` covers, in a real browser: no stored token shows the sign-in form; signing in stores the token and loads widgets with the bearer header (the harness server requires it); a 401 from `/lido/api` clears the token and shows sign-in with the refusal message.
- [ ] `bb ci` green on isaac-lido.
- [ ] The handbook chapter documents opening the doors and signing in as above.

feature-baseline: isaac-lido a5b806a4458bc1113232735fce588ae1042bc561
feature-blob: isaac-lido features/doors.feature a0ffb515c183c20129bfc3ea41f995d54a309085

## Held (awaiting human, 2026-12-05)

Escalated to human by **scrapper**@bean-isaac-9kjh. Blocking: GitHub account `slagyr-assistant` cannot push to `slagyr/isaac-lido` (SSH and HTTPS both return permission denied/403). Please grant repository write access or provide a credential authorized for this repository. Resume only after access is fixed.

Implementation is committed locally on `bean/isaac-9kjh` at `e5e7a52`; `bb ci` passed (40 specs, 7 features, 29 browser examples), and `bb bean-gate verify isaac-9kjh` passed at HEAD `e5e7a52`. No module branch could be pushed, so no landing or completion occurred.

## Landed on main (2026-12-05)

Push access restored. Rebased onto isaac-lido main, `bb ci` passed (40 specs, 7 features, 29 browser examples), and `bb bean-gate verify isaac-9kjh` passed on the squash commit. The earlier Held note is resolved.

main-sha: isaac-lido 619af61be6fe0d483eebd2ad52a8bea21f1e2ec6
