---
# isaac-ok69
title: 'Spike: op back-door audit + phone passkey on tailnet RP ID'
status: draft
type: feature
priority: normal
created_at: 2026-12-18T23:12:16Z
updated_at: 2026-12-18T23:23:44Z
parent: isaac-9dqz
---

From an agent session prove what can reach 1Password (op desktop integration, cached signin, ~/.config/op, env token). Prove a phone passkey registers and asserts against a *.ts.net origin via tailscale serve. Report findings only; no product code.


## Findings 2026-12-18 (Zane, partial: back-door half; passkey half NOT done)
Observed from an agent session (values never printed):
- OP_SERVICE_ACCOUNT_TOKEN is set in the session env; `op whoami` => SERVICE_ACCOUNT. Direct path, agent can run `op read`.
- ~/.config/isaac/op-token (mode 600, owner zane = agent user) holds the token at rest. Same user => readable by agents.
- ~/.config/op/ has config + live op-daemon.sock (srwxr-xr-x). Daemon socket reachable by the agent user.
- ~/Library/Group Containers/2BUA8C4S2C.com.agilebits exists (desktop app installed); desktop-app integration is a possible path when Micah is signed in. NOT tested.
- ~/.config/isaac/staging-session.json (600, zane) holds live staging cookies: also readable by agents. Broker should own session state too.
- Token also referenced in ~/.isaac/config/machines/dungeon-quest-work.edn (needs a look; not opened).
Conclusion: no OS-user boundary exists today; only convention. Broker must run as a different user and token must leave env, op-token file, and any machine configs.
Still to do: desktop-app integration test, phone passkey on *.ts.net RP ID.

## Findings 2026-12-18 (Zane, desktop-app half)
- 1Password.app 8.12.48 runs as user zane (the agent user). With OP_SERVICE_ACCOUNT_TOKEN unset, `op account list` succeeds and lists my.1password.com / assistantmicahmartin@gmail.com: CLI desktop integration is wired for the agent user.
- `op whoami` / `op vault list` without the token hung >25s (killed): consistent with waiting on desktop-app authorization (on-screen Touch ID/unlock). Not pushed further so as not to raise prompts. Conclusion: the only gate on that path is an on-screen approval at the Mac, while the app runs as the agent user. The broker plan must either drop CLI integration for this account or accept that on-screen approval as an approval surface.
- Network: `tailscale serve status` shows **Funnel on** for https://zanebot.tail66e5f8.ts.net, `/` → localhost:6674 (Isaac server, java) and `/humbolt` → :8745. That is public internet, not tailnet-only. The broker approval page must be on a separate tailnet-only serve (e.g. --https=8443) and must never sit under the funneled host path.

## Leftovers
- Passkey half still open: needs Micah's phone. Plan: tailnet-only test page (`tailscale serve --https=8443`), WebAuthn create()+get() with rpId zanebot.tail66e5f8.ts.net, results POSTed back to a local log.
