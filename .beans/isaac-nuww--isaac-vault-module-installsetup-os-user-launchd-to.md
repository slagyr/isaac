---
# isaac-nuww
title: 'isaac-vault: module install/setup (OS user, launchd, token handoff)'
status: draft
type: feature
priority: normal
tags:
    - needs-review
created_at: 2026-12-18T23:12:16Z
updated_at: 2026-12-19T05:27:56Z
parent: isaac-9dqz
blocked_by:
    - isaac-ajhc
    - isaac-j3c1
---

isaac modules setup vault-broker: create broker user, launchd daemon, read service-account token from tty into broker-owned Keychain/file, then purge token from Isaac env and ~/.config/op. Micah runs sudo once. Passkey registration at a local prompt.

## Requirements from isaac-ajhc review (Micah, 2026-12-21)
- Audit witness: install wires the broker's stdout checkpoints (seq + digest) to a separately owned append-only collector, with an alert on missing checkpoints. Without it the audit chain cannot prove it was not truncated.
- The approval page is served on its own tailnet-only port, never under the Funnel host path. The configured approval origin is that exact origin, port included.
- Token handoff moves the 1Password service-account token to the broker OS user (mode 600), and removes it from the agent user's reach.
