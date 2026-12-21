---
# isaac-9dqz
title: 'Epic: Vault broker — agents request logins, clients approve, model never sees secrets'
status: draft
type: epic
priority: normal
created_at: 2026-12-18T22:57:58Z
updated_at: 2026-12-18T23:12:16Z
---

## Goal
Agents (Zane, scrapper workers, Playwright) can use logins, TOTP and (later) payments **without the model ever seeing a secret**. 1Password stays the vault. We build only a broker that gates it: agents *request* named actions, a client (Lido first) *approves* with Touch ID / passkey, the broker executes.

Draft: design settled in conversation, two open questions below must be answered before dispatch.

## Decisions
- **Vault:** 1Password (dedicated vault, read-only service account). No vault of our own.
- **Broker is its own service** (separate process, separate OS user), not code in the Isaac process. A module in-process shares the shell user and could reach the token; restarts would also drop leases.
- **Delivered as an Isaac module.** `isaac modules install vault-broker`; `isaac modules setup vault-broker` provisions user, launchd daemon, and token. Isaac core only exposes a "pending approval" seam + secret-ref abstraction; the module owns broker, grants, audit.
- **Token handoff bypasses the model:** setup reads the service-account token from a tty (or `op` run by Micah), stores it in the broker user's Keychain (preferred) or a mode-600 file it owns. Never an arg/env var/chat. Afterwards remove the token from Isaac's server env and any `~/.config/op` cache.
- **Agent API (unix socket, Isaac user only):** `request(action, params)` -> id; `status(id)` -> pending|approved|denied|expired + result text. Actions are typed and named (`login{site}`, `totp{site}`, `checkout{site,max}`). Never returns secret values.
- **Client API (loopback/tailnet, TLS):** `GET /pending`, `POST /approve/{id}` (WebAuthn assertion), `POST /deny/{id}`. Transport is untrusted; only signed assertions count, so Isaac may relay.
- **Approval binding:** assertion covers hash(action, params, nonce, expiry). No swap after approval.
- **Execution:** broker fills/uses the secret itself (or hands a one-use result to a local Playwright context). Secret never routes back through the agent.
- **Domain pinning:** each secret usable only on its own origin.
- **Tiers:** staging login = standing grant; Amazon login = ~15 min lease; checkout/card = approval every use.
- **Unlock preference:** Lido + Touch ID/passkey > Touch ID on the Mac > local-prompt passphrase (last resort). Optionally keep the token encrypted at rest with a key released by WebAuthn PRF.
- **Persistence:** SQLite owned by the broker user. `grants` (id, action hash, domain, secret ref, tier, approver key id, granted_at, expires_at, revoked_at, stored assertion) + append-only `audit`. Absolute expiry timestamps (downtime counts against lease). Rows MAC'd/signed with a broker-held key so the Isaac user can't forge grants. No secret values stored.
- **First passkey registration** happens at a local prompt outside the model.

## Open questions (resolve first)
1. Can the module API install a launchd daemon under a different OS user? Needs sudo, so likely a one-time setup Micah runs.
2. Can Lido do WebAuthn (incl. PRF) and POST to a custom endpoint, not through the model? Decides passkey vs Touch ID on the Mac.
3. Back doors: confirm `op` desktop-app integration / cached signin gives agents no other path.

## Todo
- [ ] Answer open questions 1-3
- [ ] Core seam: pending-approval + secret-ref abstraction
- [ ] Broker daemon: socket API, client API, grant store, audit
- [ ] Module install/setup (user, launchd, token handoff)
- [ ] Lido approval surface
- [ ] Migrate staging: `login.mjs` -> broker `login{staging}`; update scrapper `check-staging` prompt in config/machines/tono-feature.edn
- [ ] Amazon on top (login lease, checkout per-use, Privacy.com capped card)
- [ ] Gherkin features for request/approve/expire/restart-persistence

## Verification (sketch)
- Locked/unapproved request returns pending, never a value.
- Approved request executes; the transcript contains only a status line.
- Tampered request params after approval are rejected.
- Grants survive broker restart and expire at the absolute time.
- Isaac-user shell cannot read token, DB, or forge a grant.


## Decisions (2026-12-18, Micah)
- Broker lives in its own repo, **isaac-vault**, delivered as an Isaac module; installed via isaac modules; Micah runs the one-time sudo setup.
- Separate OS user for the daemon is required (only thing keeping the token from the agent shell).
- Lido cannot yet do WebAuthn/post to a custom endpoint: becomes a Lido feature bean.
- Approval must be **remote-able from day one** (Touch ID on the Mac alone is not enough). First surface: approval page served by the broker over the tailnet (tailscale serve, HTTPS) using a phone passkey. Fallback: `isaac vault approve <id>` at Micah's own terminal over SSH (passphrase never via the model).
- Spike first: passkey on a *.ts.net RP ID from a phone (unconfirmed).
- Security-critical parts (grant verification, token handling, OS-user boundary) get Micah's review; the machine must not auto-land them.
- Delivery through a new `isaac-feature` Foreman machine (draft at /tmp/isaac-feature.edn; Micah copies into ~/.isaac/config/machines/).

## Decision 2026-12-20 (Micah): public repo, hardened by design
slagyr/isaac-vault stays public so the design must survive full source knowledge. See isaac-j3c1 for the threat-model assumption and the secrets-scan requirement.
