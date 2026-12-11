---
# isaac-z362
title: 'isaac-http: one OIDC trust rule admits several people, each their own principal'
status: in-progress
type: feature
priority: high
tags:
    - auth
    - http
created_at: 2026-12-10T23:59:28Z
updated_at: 2026-12-11T00:01:09Z
---

Repo: **isaac-http**. First half of Google sign-in for Lido (isaac-vhp8 is the Lido half and waits on this).

## Why

An OIDC trust rule under `http.auth.identity` grants one fixed principal, and its claims match one exact value. To let several people sign in through one rule (for example a Google sign-in), the rule must admit a list of people and tell them apart.

Decisions (Micah, 2026-12-07 and 2026-12-10): one identity per person; the email allow-list is part of the sign-in method's config; a method is defined once under `http.auth.identity` and reused by name.

## Change

- **A set under `:claims` matches any member.** `:claims {:email #{"ada@harbor.test" "grace@harbor.test"}}` is an allow-list. Every other value still matches exactly.
- **`:principal {:name-claim :email}`** names the principal from that claim of the verified token. The fixed `:name` form keeps working. A rule needs one of the two; config validation says so.
- **The principal handed to a handler** (`:isaac/principal` on the request) also carries `:via` (the rule id; `:token` for a bearer-hash principal) and, for an OIDC principal, the token's `:email`, `:display-name` (the `name` claim) and `:picture` when present. Today it carries only `:name` and `:scopes`.
- **The `:http/request` log entry** gains `:via` for requests admitted by a trust rule.
- **`isaac http auth list`** shows a name-claim rule as `<rule> (oidc)`, "named by <claim>", and the allowed values.
- **New feature step** (approved by Micah 2026-12-10): `a signed JWT bearer with claims:`, a key/value table merged over the fixture's default claims. It goes in `spec/isaac/http/server_steps.clj` beside the other JWT steps, backed by `oidc-fixture`. `true`/`false` cells are booleans.
- Handbook chapter: document the set match, `:name-claim`, and `:via`.

## Acceptance

- [ ] The three scenarios in `features/server/oidc_people.feature` pass with `@wip` removed.
- [ ] Unit specs cover: set match vs exact match; `:name-claim` with the claim missing from the token is refused `:claims`; a rule with neither `:name` nor `:name-claim` fails config validation; the request principal carries `:via`, `:email`, `:display-name`, `:picture`; a bearer-hash principal carries `:via :token`.
- [ ] Existing `oidc.feature` scenarios still pass unchanged.
- [ ] `bb ci` green.

feature-baseline: isaac-http d75eacb3ce7401ae562bda21da6c014494138738
feature-blob: isaac-http features/server/oidc_people.feature 993dfa2349072c21bf3a291b3e4b0de1efe9a628

## Landed on main (2026-12-10)

main-sha: isaac-http 0519df839fe3363e94a4ee6caa1a86df5c520fa7

## Implementation notes

The three people scenarios and existing OIDC scenarios pass. `bb ci`: 129 feature examples, 0 failures, 326 assertions; full specs green. Bean gate passed both on the branch and on the squash commit. Claim-named tokens are checked against the allow-list before verification succeeds; the request principal and audit log include its rule provenance.
