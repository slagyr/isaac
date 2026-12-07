---
# isaac-vhp8
title: 'isaac-lido: sign in with Google (and other methods), one identity per person, methods defined once and chosen by config'
status: draft
type: feature
tags:
    - lido
    - auth
created_at: 2026-12-07T16:10:35Z
updated_at: 2026-12-07T16:10:35Z
---

## Why

Lido signs in with one pasted static token. Before Lido goes on Yop for Tonotop, Micah wants people to sign in with their Google accounts, see who is signed in, and know who said what in a chat. Lido should offer several sign-in methods at once (pasted token, Google, later another provider), chosen by config. A sign-in method used in several places (Lido, and later other doors) is defined once and referred to by name.

Decisions (2026-12-07, Micah):
- Lido config lists the sign-in methods it allows. There can be more than one.
- A sign-in method is defined once and reused by name.
- Every signed-in person has their own identity: Lido knows who is signed in and who is chatting.
- An email allow-list is part of the sign-in method's config.
- Google Cloud setup on Yop (Web OAuth client, JavaScript origin) happens when the module is installed there. Not part of this bean.

## What exists (deployed: isaac-http 1dfefc4, isaac-google e50b84f, isaac-lido c70dbf8)

- `http.auth.principals`: named static tokens (hashed), e.g. `:micah-lido`. These already give each holder an identity.
- `http.auth.identity`: named OIDC trust rules (`:issuer :jwks :audience :claims :principal`). isaac-http checks signature, issuer, audience, expiry and exact claim matches. `:audience`/`:claims` may be config refs. Modules can register rules too (isaac-google does this for Pub/Sub). This registry is where a method gets defined once.
- Limits: a rule grants one fixed principal (everyone signed in through it is the same name); claims only match exactly.

## Design (draft)

**Define once.** A Google sign-in method is an identity rule in `http.auth.identity`. Its audience points at the Google client ID in the Google module's config, so the ID is written in one place:

```clojure
;; config/http.edn
{:auth {:identity
        {:google-tonotop
         {:issuer    "https://accounts.google.com"
          :jwks      "https://www.googleapis.com/oauth2/v3/certs"
          :audience  [:google :tonotop :oauth :web-client-id]   ; config ref
          :claims    {:email_verified true
                      :email #{"micah@tonotop.com" "…"}}         ; a set = any of (allow-list)
          :principal {:name-claim :email                         ; one principal per person
                      :scopes #{:lido}}}}
        :principals {:micah-lido {:hash "sha256:…" :scopes #{:lido}}}}}
```

(A domain rule instead of a list would be `:claims {:hd "tonotop.com"}`.)

**Choose per door.** Lido lists the methods it offers:

```clojure
;; config/lido.edn (or :lido in isaac.edn)
{:sign-in [:token :google-tonotop]}
```

- `:token`: the paste-a-token box (any `http.auth.principals` entry with the `:lido` scope).
- any other keyword: a named identity rule. Validation rejects unknown names.
- A request is accepted only if it was authenticated by one of the listed methods. A Google token that's valid for another door is refused here unless Lido lists that rule.

**Per-person identity.**
- isaac-http: `:principal {:name-claim :email}` names the principal from the verified token's claim (e.g. `micah@tonotop.com`), instead of one fixed name. Display name and picture come from the token's `name`/`picture` claims. The fixed `:name` form keeps working.
- isaac-http: a set in `:claims` matches any member (the allow-list). Exact matching is unchanged for other values.
- Lido shows who is signed in (user menu), and user messages in the transcript and audit log carry the principal who sent them.

**The sign-in page has to know its methods before anyone is signed in.** Google's button runs in the browser and needs the OAuth client ID to draw itself. Today every `/lido/api/*` route requires a token, including settings, so the page can't learn which buttons to show. Add a public `GET /lido/api/sign-in` that returns the enabled methods and their public parameters (`[{:type :token} {:type :google :client-id "…"}]`). A Google client ID isn't a secret; it's printed on every Google sign-in page.

**Browser flow (Google).** Google Identity Services script → Google-signed ID token → sent as `Authorization: Bearer` exactly like the pasted token. The token expires after an hour, and the script refreshes it silently. No Google tokens are stored on the host, and none of the `isaac google login` API-consent machinery is involved.

## Open

- Session visibility: does every signed-in person see every Lido session, or only their own (plus shared ones)?
- Trade Google's 1-hour token for an Isaac session token the host can revoke? Leaning later, not now.
- Where `:sign-in` lives: `:lido :sign-in` in config, or a generic per-route-scope setting in isaac-http so other doors reuse it.

## Acceptance (draft, scenarios to be written)

- [ ] Lido with `:sign-in [:token :google-tonotop]` accepts a pasted token and a valid Google ID token, and refuses a Google token whose email isn't on the list.
- [ ] A rule not listed in Lido's `:sign-in` is refused at Lido even though the token is valid.
- [ ] Two people signed in through the same Google rule appear as two principals, named by email, in Lido and in the request log.
- [ ] `GET /lido/api/sign-in` is public and lists the enabled methods with the Google client ID.
- [ ] Unknown names in `:sign-in` fail config validation.
- [ ] `bb ci` green on isaac-http and isaac-lido.
