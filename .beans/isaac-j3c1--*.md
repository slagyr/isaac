
## Decisions 2026-12-18 (Micah)
1. Separate hostname/RP ID: "Dunno... maybe not." Recorded as PROVISIONAL: no separate hostname; same host with origin pinned to the approval origin (port included) and challenge = hash(action, params, nonce, expiry, origin). Revisit at review; confirm with Micah.
2. Cookies: opaque session handles. Cookie values never reach the agent.
3. Drop `op` desktop-app integration for the agent user: yes.
