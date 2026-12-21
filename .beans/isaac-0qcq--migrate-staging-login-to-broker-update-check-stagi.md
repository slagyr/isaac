---
# isaac-0qcq
title: Migrate staging login to broker; update check-staging prompt
status: draft
type: feature
priority: normal
created_at: 2026-12-18T23:12:17Z
updated_at: 2026-12-18T23:23:38Z
parent: isaac-9dqz
blocked_by:
    - isaac-nuww
    - isaac-mr6o
---

Replace login.mjs usage with broker login{staging} (standing grant). Update check-staging prompt in the feature machine(s).

## Gate (Micah, 2026-12-21)
No production use of the vault broker until this bean has proven the Playwright executor and the 1Password adapter against a real browser and a real vault.
