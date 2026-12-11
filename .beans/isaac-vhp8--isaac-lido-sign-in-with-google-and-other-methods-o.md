---
# isaac-vhp8
title: 'isaac-lido: sign in with Google (and other methods), one identity per person, methods defined once and chosen by config'
status: completed
type: feature
priority: high
tags:
    - lido
    - auth
created_at: 2026-12-07T16:10:35Z
updated_at: 2026-12-11T03:55:29Z
blocked_by:
    - isaac-z362
---

Repo: **isaac-lido**. Waits on isaac-z362 (isaac-http: one trust rule admits several people, each their own principal).

## Why

Lido signs in with one pasted static token. Before Lido goes on skiff, Micah wants people to sign in with their Google accounts and to see who is signed in. Lido should offer several sign-in methods at once (pasted token, Google, later another provider), chosen by config. A method is defined once and referred to by name.

## Decisions (Micah)

2026-12-07:
- Lido config lists the sign-in methods it allows. There can be more than one.
- A sign-in method is defined once (an `http.auth.identity` rule) and reused by name.
- Every signed-in person has their own identity.
- The email allow-list is part of the sign-in method's config.
- Google Cloud setup (Web OAuth client, JavaScript origin) happens when the module is installed on a host. Not part of this bean.

2026-12-10:
- Every signed-in person sees every Lido session. Per-person visibility may come later.
- The browser keeps using Google's one-hour ID token, refreshed silently. No Isaac session token for now.
- `:sign-in` lives in Lido's config. Move it into isaac-http when a second door needs it.
- Showing who said each message in the transcript is not this bean. Micah: the context module should solve that.

## Change

**Config.** `lido.sign-in` is a vector of method names. `:token` is the pasted token (any `http.auth.principals` entry holding `:lido`). Any other name must be a rule under `http.auth.identity`; config validation rejects unknown names. Unset means `[:token]`.

```clojure
{:lido {:sign-in [:token :harbor-google]}
 :http {:auth {:identity {:harbor-google {:issuer    "https://accounts.google.com"
                                          :jwks      "https://www.googleapis.com/oauth2/v3/certs"
                                          :audience  "<web client id>"
                                          :claims    {:email_verified true :email #{"ada@harbor.test"}}
                                          :principal {:name-claim :email :scopes #{:lido}}}}}}}
```

**Enforcement.** Every `/lido/api/*` handler accepts a request only when its principal's `:via` (isaac-z362) is in `lido.sign-in`; otherwise 403. Do this in one place, not per handler.

**`GET /lido/sign-in`** (declared `:public true`; the operator lists it under `http.public`): `{"methods": [{"type": "token"} {"type": "oidc" "id": … "issuer": … "client-id": <the rule's resolved audience>}]}`, in config order. A client ID is not a secret.

**`GET /lido/api/me`**: `{"id" "name" "email" "picture" "method"}` from the request principal. `name` falls back to the id; `method` is `"token"` or the rule id.

**Turn attribution.** `message-handler` passes `:from {:kind :http :id <principal name> :name … :email …}` to the dispatch, so the turn record says who started it.

**Page.**
- On load, when signed out, fetch `/lido/sign-in` and dispatch `[:sign-in/methods methods]`. The sign-in view shows the token form only when `token` is listed, and for an `oidc` method whose issuer is `https://accounts.google.com` a `p.sign-in-with` "Sign in with Google" above the Google Identity Services button.
- Google flow: load the GIS script, `google.accounts.id.initialize` with the method's client ID, render its button; the credential (an ID token) becomes the page's bearer exactly like a pasted token. Refresh it before it expires (auto-select); a 401 returns to the sign-in view as today.
- After sign-in, fetch `/lido/api/me` and dispatch `[:me/loaded me]`; the user menu shows `div.user-menu-who` with the name, and the picture when there is one. Sign out also calls `google.accounts.id.disableAutoSelect`.
- Bump the test pin of isaac-http to the commit that lands isaac-z362 (deps.edn and bb.edn).
- Handbook chapter: `lido.sign-in`, the `/lido/sign-in` door to open, and the Google Cloud setup (Web application OAuth client, the host's origin as an authorized JavaScript origin).

## Acceptance

- [ ] The nine scenarios in `features/sign_in.feature` pass with `@wip` removed.
- [ ] Existing `doors.feature` and `user_menu.feature` scenarios still pass unchanged.
- [ ] Unit specs cover: `/lido/sign-in` omits nothing listed and adds nothing unlisted; `me` for an OIDC principal without a `name` claim falls back to the id; the `:from` of a turn sent by an OIDC principal carries id, name and email.
- [ ] Browser spec: the sign-in view with only an `oidc` method renders without the token form.
- [ ] `bb ci` green.

feature-baseline: isaac-lido 274706e0ec1df8f6423f050393adfe2f226c9fb2
feature-blob: isaac-lido features/sign_in.feature ec2de7947281bd96557805d42e6f203e11210792

## Planner note (2026-12-10, after dispatch)

A person admitted by an OIDC rule should arrive on the turn as a handle, so isaac-contacts can name them: `:from {:kind :handle :comm :lido :id <email> :name <display name> :email <email> :authenticated true}`. Agent's identifiers only resolve `:kind :handle`. A pasted-token principal stays `{:kind :http :id <principal name>}`, as the scenario asserts. This refines the Turn attribution paragraph above; no scenario changes.

Implementation landed: isaac-lido main@1bae091 (bean/isaac-vhp8). `bb ci` green; `bb bean-gate verify isaac-vhp8` exit 0 on main. Sign-in feature scenarios: 9 passing, no @wip.

Checkpoint (scrapper@bean-isaac-vhp8): Implemented sign-in configuration, API policy, Google page, docs and nine scenarios; isaac-lido main@1bae091 and bean/isaac-vhp8 pushed. Last bb ci green and bean-gate exit 0 before planner refinement. Next: implement planner note: OIDC :from must be an authenticated :handle for contacts; pasted tokens stay :http. Resume at isaac-lido-vhp8/spec/isaac/lido/http_spec.clj:275, then src/isaac/lido/http.clj:249; rerun bb ci and gate, land follow-up and complete bean.

Final: planner refinement landed isaac-lido main@37e3779; OIDC turn starters are authenticated Lido handles; token starters remain HTTP principals. bb ci green (204+ specs, 115 feature scenarios, 190 browser specs); bean-gate exit 0 on main@37e3779.
