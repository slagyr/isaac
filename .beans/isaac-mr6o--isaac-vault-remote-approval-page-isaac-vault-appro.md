---
# isaac-mr6o
title: 'isaac-vault: remote approval page + isaac vault approve CLI'
status: draft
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
