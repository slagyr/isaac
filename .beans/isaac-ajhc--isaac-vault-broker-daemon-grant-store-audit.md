---
# isaac-ajhc
title: 'isaac-vault: broker daemon, grant store, audit'
status: in-progress
type: feature
priority: normal
tags:
    - needs-review
created_at: 2026-12-18T23:12:16Z
updated_at: 2026-12-21T16:18:20Z
parent: isaac-9dqz
blocked_by:
    - isaac-mqdl
    - isaac-j3c1
---

The broker daemon in the new public repo slagyr/isaac-vault: agent socket API, client API, WebAuthn verification, grant store and audit. It never returns secret values. Micah reviews it (needs-review); the machine does not count it done without him.

## Scope (isaac-vault)
- **Bootstrap the repo** following the isaac module repos (isaac-hail is the model): `deps.edn`, `bb.edn` with `spec`/`features`/`ci` tasks, gherclj feature steps under `feature-steps/`, speclj specs, CI. Add `gitleaks` to `bb ci` and to CI. CI must not run PR code with secrets.
- **Agent API (unix socket):** `request(action, params) -> {id status}` and `status(id) -> {status result}`. Statuses: pending | approved | denied | expired | failed. Params are validated against a typed schema per action (login{site}, checkout{site,max}). Unknown actions return the fixed error `unknown action`. Errors are fixed strings with no secret material.
- **Client API:** list pending (id, broker-written summary, expiry), approve(id, WebAuthn assertion), deny(id). Requests expire 5 minutes after creation.
- **Challenge:** hash(action, params, nonce, expiry, approval origin). The clientDataJSON origin must equal the configured approval origin, port included. Challenges are single-use and bound to the request id. Check signCount.
- **Execution:** behind an executor seam. Tests use a fake browser; real Playwright comes later. Before filling, compare the final navigated origin, after redirects, with the secret's pinned origin exactly (https only). The agent gets back a status line and an opaque session handle (`s-1`), never cookie values.
- **Vault:** behind a vault seam (fake in tests; 1Password adapter reads by ref).
- **Grants:** SQLite owned by the broker; tier comes from broker policy (standing | lease | per-use) with absolute expiry. Each grant stores its assertion, and the broker verifies it again against the registered key before every use. Rows written by anyone else are rejected (`:grant/invalid`). Per-use grants are consumed with a compare-and-set, so exactly one execution spends them.
- **Audit:** append-only and hash-chained. A verify operation reports the first broken entry.
- **Config:** the approval origin, socket path and DB path come from config outside the repo. No hostnames, ports or paths are committed.
- **Docs:** publish a sanitized `THREAT_MODEL.md` from isaac-j3c1 (design only, no machine specifics).

## Acceptance
- All `@wip` scenarios pass with `@wip` removed, in isaac-vault `features/broker/approval.feature` (10) and `features/broker/grants.feature` (8). No other .feature changes.
- `bb ci` is green, including gitleaks.

## Review checklist (Micah)
- Threat model isaac-j3c1 items 1-8 and 12-14 are covered. Decision 1 is PROVISIONAL (same host, origin pinned with port, challenge binds origin): confirm or change it here.
- Assume the attacker has read all of the source (public repo).

## Leftovers
- Rate limit and pending-request cap per action (j3c1 item 6): not specified here. Add a bean if review wants it before nuww.
- Key registration, revoke-key, OS user, launchd and token handoff go to isaac-nuww. The approval page and `isaac vault approve` go to isaac-mr6o.
- The real Playwright executor and the 1Password adapter against a live vault are proven in isaac-0qcq (staging migration).
- The isaac-agent tool that calls the agent socket, and registering the module as an approval source on the isaac-mqdl seam, go to isaac-mr6o, once mqdl has landed.

feature-baseline: isaac-vault f86519cee6629ea592af519718a682056a01c356
feature-blob: isaac-vault features/broker/approval.feature 502fa57150522d7111167d09e0f3f03eaa6b7a3c
feature-blob: isaac-vault features/broker/grants.feature f87b86b4e6ad9bad22ca7db86641f1058550883e


## Worker checkpoint

Done: pushed `c964c21` to `isaac-vault:bean/isaac-ajhc`; broker and grants, all 18 frozen scenarios, Unix socket and client listeners, 1Password SDK adapter, external startup config, independent audit checkpoints, CI with Gitleaks, and the sanitized threat model. Latest `bb spec`: 29 examples, 0 failures. Next: review daemon shutdown, wire boundaries and final test coverage starting at `isaac-vault/src/isaac/vault/daemon.clj:123`, run `bb ci`, rerun `bb bean-gate verify isaac-ajhc`, and keep the implementation on the branch for Micah’s required review before merge.
