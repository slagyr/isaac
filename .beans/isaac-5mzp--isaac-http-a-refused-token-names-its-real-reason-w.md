---
# isaac-5mzp
title: 'isaac-http: a refused token names its real reason when two rules trust one issuer'
status: in-progress
type: bug
priority: normal
tags:
    - auth
    - http
created_at: 2026-12-12T21:34:04Z
updated_at: 2026-12-12T21:35:12Z
---

Repo: **isaac-http**.

## Why

A host can trust one issuer through two rules: a module's rule for a push door (isaac-google registers one per organization, audience = the push endpoint) and an operator's rule under `http.auth.identity` for people signing in (audience = the sign-in client). On the skiff, a person's expired Google sign-in token is logged as `:auth/refused :reason :audience`, which sends whoever reads the log looking at the client ID instead of at expiry.

Cause: `oidc-identity` in `src/isaac/http/http.clj` verifies the bearer against every rule and reports the first refusal that is not `:issuer`. Registered rules come first, and `oidc/verify` checks the audience before expiry, so the push rule's `:audience` hides the sign-in rule's `:expired`.

## Change

When no rule accepts the token, report the refusal from a rule whose issuer and audience both matched the token (its real reason: `:expired`, `:nbf`, `:claims`, `:signature`, `:jwks-unavailable`). Fall back to `:audience` only when no rule's audience matched. Accepting a token is unchanged.

## Acceptance

- [ ] The scenario "an expired token is refused as expired when another rule trusts the same issuer for a different audience" in `features/server/oidc.feature` passes with `@wip` removed.
- [ ] Unit specs cover the choice of reason: an audience-matched rule's refusal wins over another rule's `:audience`; with no audience match the reason stays `:audience`.
- [ ] Existing `oidc.feature`, `oidc_people.feature` and `principals.feature` scenarios pass unchanged.
- [ ] `bb ci` green.

feature-baseline: isaac-http 0d37cb7d6f8484087d7a75a516f354f32aef59cd
feature-blob: isaac-http features/server/oidc.feature 0c4d72a6d9624d8fde51771a96313d00046b97ee 224

## Implementation and verification (2026-12-12)

- Prioritize a non-issuer, non-audience refusal over a different rule's audience refusal; preserve successful verification and audience fallback.
- Added two middleware unit specs for the reason selection; removed only the baselined scenario's `@wip` tag.
- Focused scenario: 1 example, 0 failures, 2 assertions. `bb ci`: 130 feature examples, 0 failures, 328 assertions; unit specs green. `bb bean-gate verify isaac-5mzp`: PASS on branch and squash commit.

## Landed on main (2026-12-12)

main-sha: isaac-http 703fd461c016ce51452d131dfed1ffba85ff3e21
