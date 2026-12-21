---
# isaac-mr6o
title: 'isaac-vault: remote approval page + isaac vault approve CLI'
status: todo
type: feature
priority: normal
tags:
    - needs-review
created_at: 2026-12-18T23:12:17Z
updated_at: 2026-12-19T05:27:56Z
parent: isaac-9dqz
blocked_by:
    - isaac-ajhc
    - isaac-mqdl
    - isaac-j3c1
---

Approval page served by broker over tailnet (passkey on phone) and an `isaac vault approve <id>` fallback at Micah's terminal. Remote from day one.

## Requirements from isaac-ajhc review (Micah, 2026-12-21)
- Before the approval page ships: a per-action rate limit and a cap on pending requests (j3c1 item 6), so a compromised agent cannot cause approval fatigue.
- The page serves only trusted content on its own tailnet-only origin (shared-host decision accepted on that condition).

## Scope (isaac-vault)
- Approval page served by the daemon on the approval origin only (exact origin, port included; anything else 404). Renders the broker-stored request and summary, runs the WebAuthn `get()` for that request's challenge, posts the assertion to the existing client API. Headers: `Content-Security-Policy: default-src 'self'; frame-ancestors 'none'`, `nosniff`, `no-store`. No third-party content.
- Limits (j3c1 item 6, Micah's review condition): config `max-pending` and `per-action-per-minute`. Refusals are fixed strings `too many pending` / `rate limited`, audited as `:request/throttled` with reason.
- `isaac-vault approve <id>` terminal fallback: approver passphrase read from a terminal only (not args, env, or pipe); stored as a slow hash in the broker home; never logged or audited. `isaac-vault set-passphrase` at a root terminal sets it. Audit key `terminal`.
- isaac module glue: register the broker as an `:isaac.agent/approval-sources` source (isaac-mqdl seam), listing pending requests with the broker summary, and an agent tool that calls request/status on the agent socket.

## Acceptance
- All `@wip` scenarios pass with `@wip` removed in isaac-vault `features/broker/limits.feature` (3), `features/broker/approval_page.feature` (5), `features/broker/terminal_approve.feature` (4). No other .feature changes.
- `bb ci` green, gitleaks clean.

## Review checklist (Micah)
- j3c1 items 1, 2, 6, 13. A process can allocate a pty, so the terminal check only blocks pipes; the passphrase being unknown to the agent is the real gate.
- The page origin must be the tailnet-only port set by isaac-nuww's setup.

## Leftovers
- Lido approval surface is isaac-9el0.
- Tailscale serve config for the port is Micah's manual step (documented), not automated.

feature-baseline: isaac-vault 7dbcfbe60a61a293a1cf77bd74c9f02c0617dee8
feature-blob: isaac-vault features/broker/limits.feature aee6598d84aec9cfd2a80541eba857f7f63c698d
feature-blob: isaac-vault features/broker/approval_page.feature 006e57f78aa3ea4ae4b11dc867fe7c37c4b7d5f7
feature-blob: isaac-vault features/broker/terminal_approve.feature a96fb3699f9836d73136c0fcdc84b63d4c1a21c5
