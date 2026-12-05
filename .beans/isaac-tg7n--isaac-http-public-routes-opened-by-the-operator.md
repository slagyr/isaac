---
# isaac-tg7n
title: 'isaac-http: public routes, opened by the operator'
status: in-progress
type: feature
priority: normal
tags:
    - http
created_at: 2026-12-05T20:43:02Z
updated_at: 2026-12-05T20:44:11Z
---

## Why

isaac-http has no public routes. A route with no `:scope` requires `:*`, and once auth is on (principals, an identity rule, or a presented bearer) every request needs a credential. A web page cannot work that way: the browser fetches the page shell, stylesheet and scripts before it can sign in. isaac-lido needs this for its page, and isaac-google's OAuth callback works around it today with a narrow code verifier.

Decision (2026-12-05, Micah): public routes with operator opt-in. A route is public only when its module declares it eligible AND the operator lists its path. Neither can open a door alone.

## Design

- **Module side:** an `:isaac.http/route` entry may carry `:public true` next to its `:scope`. That makes it eligible, not public. Store the flag through `routes/register-route-entry!` → `register-route!` (`src/isaac/http/routes.clj`).
- **Operator side:** `:http :public` is a set of route paths, written exactly as the route declares them (e.g. `"/lido/public/*"`). Add it to the `:http` slice schema in `resources/isaac-manifest.edn` so it is a known key.
- **Both must agree.** In `wrap-auth` (`src/isaac/http/http.clj`), a request whose matched route is declared public AND whose path is listed in `:http :public` skips the credential check and carries no principal. Everything else keeps today's behavior: a listed path whose route is not declared public stays behind its scope.
- **Config is read per request,** so removing a path closes the door on reload with no restart.
- **Still applied to public requests:** burst throttling and the `:http/request` log line. The log line gets `:public true`.
- **Visibility:** at server start and on every config reload, log one `:http/public-route` entry with `:path` per route that is actually open (declared AND listed).
- **`config validate`** warns (stderr, exit 0) about a path in `:http :public` that no loaded route declares public, naming `http.public` and the path. The existing validators are registered near the top of `resources/isaac-manifest.edn` (`isaac.http.auth/validate-identity-rules`). The declared routes come from the loaded modules' `:isaac.http/route` entries.
- **New step** (`spec/isaac/http/server_steps.clj`, next to the other fixture-route steps): `a fixture route GET "…" requires scope "…" and is declared public`.
- **Handbook:** the isaac-http chapter gets a "Public routes" section: what it is, how to open one (both halves), how to verify (the startup log), and troubleshooting (a listed path still answers 401: its route is not declared public; `config validate` names it).

## Out of scope

- `/status` stays as it is.
- isaac-google's callback verifier and isaac-lido's own routes move onto this in follow-up beans.

## Acceptance

- [ ] `isaac-http` `features/server/public_routes.feature`: all six scenarios pass with `@wip` removed. Every other feature stays green.
- [ ] `bb ci` green on isaac-http.
- [ ] The isaac-http handbook chapter documents public routes as described above.

## Work checkpoint (2026-12-05)

Done: route registry preserves public eligibility; auth skips credentials on the two-key match; request logging annotates public traffic; manifest schema/check and reload observer drafted; all six @wip tags removed. Latest `bb features features/server/public_routes.feature` is RED at SCI analysis: `crew-schema-error?` referenced before declaration in `spec/isaac/http/server_steps.clj:188`. Earlier run had 3 failures (reload rejected for `defaults.frequencies.crew`, config validate stderr assertion, reload log). Next: declare/move `crew-schema-error?` before line 188, rerun focused feature, diagnose validator stderr and observer, add handbook and specs, run bb ci and gate. No green commit yet.

feature-baseline: isaac-http bb94962714119ace00729c206dc6b7ad70aeec2d
feature-blob: isaac-http features/server/public_routes.feature a045e10d3cf7fcfbaeca313fa8999bb14ca486c8
