---
# isaac-ajhc
title: 'isaac-vault: broker daemon, grant store, audit'
status: completed
type: feature
priority: normal
created_at: 2026-12-18T23:12:16Z
updated_at: 2026-12-21T16:55:01Z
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

Done: implementation and tests pushed to `isaac-vault:bean/isaac-ajhc` at `721baee2cd17c366dba4779aae61c7a02c246587`. Local `bb ci` passed (31 specs, 18 baseline scenarios, Gitleaks clean), the Java 21 GitHub push CI passed, and `bb bean-gate verify isaac-ajhc` passed on the bean branch. Only `@wip` tags changed in the feature files. Next: review PR #1, then rebase, rerun CI and the bean gate, and land only after the required approval. Review entry points: `isaac-vault/src/isaac/vault/approval.clj:80` and `isaac-vault/THREAT_MODEL.md:1`.

## Held (awaiting human, 2026-12-21)

PR: https://github.com/slagyr/isaac-vault/pull/1 (Micah requested as reviewer). Implementation and acceptance are green. Blocking: the bean and parent epic require Micah’s security review before merge, including confirming or changing the provisional shared-host RP ID with exact port-inclusive origin binding. The bean remains `in-progress` with `needs-review`; no implementation was merged. Resume on explicit review.

Java 21 CI: https://github.com/slagyr/isaac-vault/actions/runs/50844859588. Setup and live Playwright/1Password validation remain in their existing follow-up beans.

## Review outcome 2026-12-21 (Micah)
Approved to resume and land. Conditions recorded as requirements on isaac-nuww and isaac-mr6o (audit collector, tailnet-only port, rate limit and pending cap). Nothing goes live until isaac-0qcq has run against a real browser and a real vault.

## Landed on main (2026-12-21)

main-sha: isaac-vault 18cbfeab0fde2ece1207f3425ac406a73370e057

Landed the checkpoint approved in the review outcome above without code changes. Java 21 `bb ci` passed after rebase (31 specs, 18 scenarios, Gitleaks clean), and the bean gate passed on the squash commit before push. Landing is not deployment: live browser and vault validation remains in isaac-0qcq, with the other review conditions tracked in isaac-nuww and isaac-mr6o.

GitHub Actions: [Vault CI on the landed commit](https://github.com/slagyr/isaac-vault/actions/runs/50851366414) passed.
