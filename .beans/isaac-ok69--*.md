
## Findings 2026-12-18 (Zane, passkey half) — PASS
- iPhone registered a platform passkey (ES256, UV required) and asserted against rpId zanebot.tail66e5f8.ts.net via tailnet-only `tailscale serve --https=8443`. Server result: {"ok":true,"sigOk":true,"rpOk":true,"up":true,"uv":true} (page output pasted by Micah).
- Origin check includes the port (https://zanebot.tail66e5f8.ts.net:8443); Micah first got "Unauthorized" by omitting :8443 (Tailscale serve, not the app).
- Caveat: the passkey RP ID is the hostname, ports ignored. The Funnel-exposed Isaac server shares it, so approval challenges must bind to the specific request and be verified server-side; origin check must pin :8443.
- Cleanup done: serve :8443 off, spike server stopped, cred.json deleted. Code left at ~/spike-passkey/server.js as reference.
