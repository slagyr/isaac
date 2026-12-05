---
# isaac-gi7l
title: 'isaac-google: the OAuth callback becomes an operator-opened public route'
status: completed
type: task
priority: normal
tags:
    - google
created_at: 2026-12-05T20:49:44Z
updated_at: 2026-12-05T21:13:09Z
blocked_by:
    - isaac-tg7n
---

## Why

isaac-http now has operator-opened public routes (isaac-tg7n). isaac-google's OAuth callback predates them: it opens itself with a code verifier (`isaac.google.door/callback-verifier`, registered by `register-callback!` from `isaac.google.component`) that grants a narrow principal on `GET /google/oauth/callback`. Registering any verifier turns isaac-http auth on for the whole server, so a host gets auth just by configuring a Google organization. The callback should be an ordinary public route instead.

## Design

- The `GET /google/oauth/callback` entry in `resources/isaac-manifest.edn` declares `:public true` and keeps `:scope :google/oauth-callback`. Update the manifest comment above it.
- Delete `callback-verifier`, `register-callback!`, `CALLBACK-PRINCIPAL` and the component's call to it, along with their specs.
- `isaac google login` for an organization with `oauth.redirect-base` set prints, after the consent URL, `/google/oauth/callback is not open on this host; add it to http.public` when `http.public` does not list that path. The login still waits; the operator can fix config and retry the browser step.
- Repin isaac-http in `deps.edn` (every alias) to the isaac-http main commit that landed isaac-tg7n, keeping foundation pins coherent with isaac-http's.
- Handbook, "The Pub/Sub push door and OAuth callback": the callback is a public route the operator opens with `config set http.public …` (show the set form); add a troubleshooting entry for a consent redirect answering 401 (the path is not in `http.public`).

## Upgrade note

A host that finishes logins at its own callback (`oauth.redirect-base` set) must add `"/google/oauth/callback"` to `http.public` when it takes this version, or the consent redirect answers 401. The deploy train handles that; the bean does not touch any host.

## Acceptance

- [ ] `isaac-google` `features/oauth_callback.feature`: all four scenarios pass with `@wip` removed. Every other feature stays green.
- [ ] `bb ci` green on isaac-google.
- [ ] One-time check: `git grep -n -E 'callback-verifier|register-callback' -- src spec` in isaac-google prints nothing.
- [ ] The handbook chapter describes opening the callback through `http.public`.

feature-baseline: isaac-google b692260bd0c7e27c867971347bd90bfea2cf90e6
feature-blob: isaac-google features/oauth_callback.feature fd8331457454a6cb48d6b2f8d4ed32387fc0806b

## Landed on main (2026-12-05)

main-sha: isaac-google 62d9fbc4caca03c717f66744968c7f66dc5339f8

Acceptance: `bb ci` green (264 specs, 46 features); `features/oauth_callback.feature` 4 examples, 28 assertions; `bb bean-gate verify isaac-gi7l` PASS on landed main; no callback verifier or registrar remains in src/spec. Handbook documents `http.public` and 401 troubleshooting.
