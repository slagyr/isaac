---
# isaac-ajhc
title: 'isaac-vault: broker daemon, grant store, audit'
status: draft
type: feature
priority: normal
tags:
    - needs-review
created_at: 2026-12-18T23:12:16Z
updated_at: 2026-12-19T05:27:56Z
parent: isaac-9dqz
blocked_by:
    - isaac-mqdl
    - isaac-j3c1
---

New repo isaac-vault. Unix-socket agent API (request/status), client API (/pending, /approve, /deny), WebAuthn verification, approval bound to hash(action,params,nonce,expiry), domain pinning, SQLite grants + append-only audit, MAC'd rows, absolute expiry, survives restart. Never returns secret values. Security review by Micah.
