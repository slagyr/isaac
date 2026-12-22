---
# isaac-xi49
title: 'cli-server: confirm every reattach (attach-ack), 30 s configurable grace, detached cap, no ghost streams'
status: in-progress
type: bug
priority: normal
created_at: 2026-12-21T15:24:46Z
updated_at: 2026-12-22T15:07:29Z
---

## Problem

`isaac remote … -- acp` keeps a hosted command alive across a dropped socket by
reattaching to its stream inside cli-server's grace window. Three things go wrong today:

1. **Idle reattach wedges the deployed proxy.** `attach-stream!` sends nothing on a
   successful attach unless it has buffered output, and an idle `acp` command has none.
   The proxy (76b97f1 … 988f083, proxy.clj identical) blocks in `first-frame!` forever,
   `conn*` stays on the dead socket, and the next prompt is lost. Measured e2e (cli-attach-ack):
   the next prompt timed out at 95 s and Isaac never stored it.
2. **The 2 s grace is too short.** `(def ^:dynamic *grace-period-ms* 2000)`, not config.
   The proxy's backoff lands at about 0, 0.4, 0.9, 1.9, 4.0 s, so any drop over about 2 s
   restarts the command. A turn in progress is reported to the client as failed, though
   Isaac finishes it and stores the answer (cli-grace-window, `turn5-base`; re-measured
   here: `base-turn5`, the remote restarted and the page showed an empty `end_turn`).
3. **Leaks.** With grace 0 the detached stream was never destroyed (the expiry token
   was never stored). A cancelled command's last stderr line (`InterruptedException`)
   arriving after `destroy-stream!` recreates `streams[id]` as `{:buffer [...]}`, and nothing
   removes it ("ghost entries", on every grace expiry today). Nothing caps how many
   detached commands are held.

## Fix (`server-stack.diff`, `src/isaac/cli_server/dispatch.clj` +52/−11, manifest +5/−1)

- **attach-ack.** `attach-stream!` sends `{"type":"attach-ack","stream-id":…}` first on
  every successful attach, before the replayed buffer. Old proxies render only
  stdout/stderr, so they ignore it.
- **`config:cli-server.grace-ms`, default 30000.** Read when the socket drops (hot
  reload reaches running commands). Negative is clamped to 0; 0 cancels at once.
  `*grace-period-ms*` defaults to nil and still overrides when bound. `start-ack` carries
  `"grace-ms"`. Why 30 s: Wi-Fi roam / DHCP renew 2–10 s, network switch / VPN 10–20 s; well
  under the proxy's 120 s window; at 10 s a 10 s drop is a coin flip.
- **`config:cli-server.max-detached`, default 32.** Past it, `disconnect-stream!` cancels
  the oldest detached streams (by `:detached-at`), logged as `:cli/command-finished`
  `:reason :detached-limit`. Attached streams don't count. The grace timer is the age bound.
- **No ghost entries.** `route-frame!` drops output for a stream that no longer exists.
- **Zero-grace leak fixed** (the token is stored before `expire-grace!`).
- Test-only: the feature reset disconnects with grace 0 and fires leftover grace timers;
  the `fx-block` fixture signals once its shutdown fn is registered (a pre-existing race:
  1 run in 8 failed on base under load); new `fx-late` fixture.
- Docs: PROTOCOL.md (attach-ack, start-ack `grace-ms`, the config) and the handbook's
  "How to change it".

## Acceptance

All counts from cli-reconnect-stack on 129e4dc (origin/main):

| check | base (main + test hunks only) | with the diff |
|---|---|---|
| `grace_window_spec` (6) | 6 failures | 0 |
| `detached_cap_spec` (5) | 4 failures (the "attached don't count" guard passes) | 0 |
| `dispatch_spec` (18) | 3 failures (2 attach-ack, start-ack equality) | 0 |
| `handbook_chapter_spec` (4) | 0 | 0 |
| `features/cli/endpoint.feature`, the 10 new scenarios | 9 failures (the "attached don't count" guard passes) | 0 |
| `features/cli/endpoint.feature`, whole file (31) | not run (each failing scenario waits 15 s) | 31/0 |

New bound scenarios in `endpoint.feature`: reattach to a silent command is acked at once;
the ack precedes the buffer; grace from config + advertised in start-ack; 30 s default;
grace change reaches a running command; zero grace cancels at once; negative grace is
zero; past the cap the oldest is cancelled (logged `:detached-limit`); attached commands
don't count; a cancelled command's late output leaves no stream entry.

- Mutation: 13 server mutants (S1–S2 attach-ack, A1–A6 grace, C1–C5 cap/ghost), 13 killed.
- `bb ci` on the stack, once, under the lab lock: **exit 0**. config-bypass-lint ok; specs 34/0; features 31/0.
- E2E (jailed grok-only sandbox, page v5-minus-05), with the proxy bean (README §4):
  - restart during reconnect
  - 0.35 s cut with a prompt typed during it
  - 5 s cut with a turn in progress

  All three were RED on base and GREEN on the stack. On the 5 s cut the stack reattached 340 ms after the link came back, against base restarting the command 3.3 s after it.
  The lab's check.sh run got 5 of 6 e2e runs as expected. In the sixth, `stack-turn5`, the seed turn failed before the drop (grok didn't echo it exactly). That probe passed when re-run alone. See the README's Check section.
- Compatibility, deployed proxy (988f083) against this server (README §6):
  - An idle drop **reattaches**, and the next prompt is answered and stored. On today's server the same drop wedges.
  - A prompt typed *during* the drop is still lost. That needs BEAN-2.
  - The proxy spec and feature "COMPAT the attach-ack never reaches the client" pass on 988f083 unmodified.

## Version

0.3.1 → **0.4.0** (new protocol frame, new start-ack field, two config keys). Bump the
`:isaac.cli-server` pin in isaac `modules.edn` (now 129e4dc).

## Not in this bean

- Per-stream byte cap on the detached buffer (a 1000-chunk reply is about 0.5 MB, estimated, not measured).
- stdin sequence numbers for half-open sockets on a reattach (cli-attach-ack DESIGN-stdin-seq.md).

## Polish (cli-reconnect-polish, `server-polish.diff`)

- **attach-ack carries `grace-ms`.** `attach-stream!` now sends
  `{"type":"attach-ack","stream-id":…,"grace-ms":N}`, with N read from live config at the
  reattach (`grace-ms`, the same fn start-ack uses). A grace change made while a command runs
  now reaches the running proxy at its next reattach, not only after a fresh start.
  `dispatch.clj` +1/−1. PROTOCOL.md documents the field and the client rule: replace the
  window; with no field (an older server), keep the one you have.
- **Compat.** Old proxies (988f083) render only stdout/stderr frames and ignore
  `attach-ack`, whatever fields it has. That is in the code (`handle-frame!` → `render-frame!`),
  and the proxy example "COMPAT never shows an attach-ack carrying grace-ms to the client"
  passes on the pre-polish proxy.
- **Tests.**
  - `grace_window_spec`: 2 new examples (a hot-reloaded value, and the default). On the stack
    without this src hunk: 8 ex, 2 failures; with it: 0.
  - `dispatch_spec`: the exact attach-ack frame assertions now include `:grace-ms 5000`
    (18 ex: 1 failure without the hunk, 0 with it).
  - `endpoint.feature`: new scenario "attach-ack advertises the grace window in force when the
    client reattaches" (1/1 failure without, 0 with). The whole file is 32/0.
  - The new spec helper fires its own grace timer, so no detached stream outlives the example.
    A first version leaked one, and `detached_cap_spec` failed when it ran after it.
- **Mutation:** S1 (no grace-ms) and S2 (default, not live config): both killed.
- **Full suite:** `bb ci` on stack + polish, once, under the lab lock: **exit 0**. config-bypass-lint ok; specs 36/0; features 32/0.


## Lab artifacts

Patches and proof live in the zane-lab repo (~/agents/zane-lab, pushed): experiments/cli-reconnect-stack/server-stack.diff then experiments/cli-reconnect-polish/server-polish.diff. Base 129e4dc (isaac-cli-server main, verified unmoved 2026-12-21). Approved by Micah 2026-12-21 with the 30 s grace default. After landing, bump the isaac-cli-server pin in isaac modules.edn.

feature-baseline: isaac-cli-server 12516c9de4b86c842cccd0b6ce5b196bb91283b7
feature-blob: isaac-cli-server features/cli/endpoint.feature f8d8279d4ca2ce1b9c3e82e51d3a9d7033de4130

## Implementation checkpoint

Approved server stack and polish are on `isaac-cli-server:bean/isaac-xi49`. Specs-only red run: 15 expected failures on the baseline. Added lifecycle coverage for a timer firing before its handle is published, a stale timer after a second disconnect, and same-timestamp eviction. Server `bb ci` is green (39 specs, 32 scenarios); only the 11 planned `@wip` tags were removed. Next: tighten deterministic feature fixtures and docs, rerun gate and CI, squash server, and repin the Isaac registry to the server main SHA.

## Landed on main (2026-12-22)

main-sha: isaac-cli-server 9dcdd472e57b8aea9af78f2bd18eb42b3754469e
main-sha: isaac 3931450a060204e93412b8607013bf3b27cd7761

CLI server 0.4.0 and its registry pin are both on main. Only the 11 frozen `@wip` tags were removed. `bb ci`: server config-bypass lint passed, 39 specs and 32 scenarios passed; Isaac registry suite 79 specs passed. Re-ran the 13 server stack mutations and two polish mutations on an isolated copy of the final tree, plus a same-timestamp eviction-order mutation: 16/16 killed. GitHub CLI-server CI passed (run 51090534371). Live-model ACP E2E and deployed-proxy compatibility results above are from the lab, not rerun in this work turn.
