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
