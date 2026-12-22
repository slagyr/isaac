---
# isaac-n6hr
title: 'isaac-cli-proxy: keep every prompt across a reconnect, 250 ms retries, errors on give-up'
status: in-progress
type: bug
priority: normal
created_at: 2026-12-21T15:24:48Z
updated_at: 2026-12-22T16:46:37Z
blocked_by:
    - isaac-xi49
---

## Problem

`isaac remote <url> -- acp` loses prompts whenever its socket goes away:

1. **Server restart** (cli-proxy-reconnect-fix). A prompt written while the proxy
   reconnects goes into the dead socket; `ws-send!` throws `Output closed`, the stdin pump's
   `try` sits outside its `loop`, so the pump dies; then `start-fresh!` prints an empty
   `{"stopReason":"end_turn"}` for a prompt the server never saw. Also: the in-flight id is
   never cleared (a finished prompt is answered again after the next restart), only one id
   is tracked, the synthesized line has no newline, and the replayed `session/load` history
   leaks into the live answer.
   Re-measured here (`base-restart`, deployed proxy.clj): 1st send ends `end_turn` with the
   wrong body, 2nd send times out.
2. **Socket drop, Isaac alive** (cli-attach-ack). A reattach waits for a first frame with
   no timeout; against a server without attach-ack and an idle command, forever.
   Re-measured (`base-drop`): no `reattached`, the prompt typed in a 0.3 s drop timed out
   at 30 s and was never stored.
3. **Give-up** exits with only EOF; held and unanswered requests get nothing.
4. **Backoff vs grace** (cli-grace-window). 250/500/1000/2000/4000/5000 ms backoff wastes
   the server's (new) 30 s grace: A alone reattaches a 10 s drop 3.5 s late.

## Fix (`proxy-stack.diff`, `src/isaac/cli_proxy/proxy.clj` +192/−65)

In the order the four lab diffs stack (each was verified on its own first):
1. **fix.diff**: an outbox that holds lines while the connection is down and flushes them
   under the same lock once restored, after the replayed handshake; the pump survives a
   failed send; every prompt the old server took and never answered gets a JSON-RPC
   `-32603` "server restarted before answering" error, one per line, never `end_turn`;
   in-flight ids are a set and cleared on response; replayed handshake output is dropped
   by response id (exact, frame-cut-proof).
2. **proxy-attach-ack.diff**: `first-frame!` timeout arity; a reattach waits at most
   `*attach-quiet-ms*` (1000) and treats silence as success (an old server answers an
   attach synchronously with the buffer or an `unknown stream` error). No hunk is needed
   for attach-ack itself: any non-error first frame already counts.
3. **proxy-giveup.diff**: on give-up (window spent, or the fresh start after
   unknown-stream fails), each held request and each unanswered prompt gets
   `-32603 "isaac remote: could not reconnect to the server; this request was not completed"`.
4. **proxy-fast-retry.diff**: keep `start-ack`'s `grace-ms`; retry every 250 ms while
   `elapsed < grace-ms`, then back off from 250 ms again; a server that advertises none
   gets 2000 ms, exactly the old hardcoded grace.

Rebase onto origin/main: nothing to do. origin/main is still 988f083, and the four
diffs apply in order with no fuzz.

## Acceptance

Counts from cli-reconnect-stack on 988f083 (base = main + the diff's spec/ and features/ hunks):

| check | base | with the diff |
|---|---|---|
| `reconnect_spec` (7) | 7 failures | 0 |
| `attach_ack_spec` (7) | 6 failures alone, 7 under load (the COMPAT "attach-ack never reaches the client" example passes on base; under load it times out) | 0 |
| `grace_retry_spec` (4) | 4 failures | 0 |
| `proxy_spec` (10) | 0 | 0 |
| `features/reconnect.feature` + `grace_retry.feature` (18, all bound, no @wip) | 17 failures (the COMPAT ack guard passes, as it should) | 0 |

Bound scenarios (18): prompt during a restart reaches the restarted server; held prompt
released by attach-ack; quiet attach to an old server; give-up errors; failed send keeps
the pump; half-open socket; prompt during a fresh start; unanswered prompts fail loudly;
finished prompt not re-answered; replayed history never reaches the client; late
unknown-stream after a quiet attach fails loudly; COMPAT ack never shown + buffer in order;
COMPAT old server replaying a buffer; give-up after a failed fresh start; 10 s drop under
30 s grace = 250 ms waits; backoff from 250 after the window; no advertised grace = 2 s
fast; a fresh start's grace replaces the old one.

- Mutation: 29 proxy mutants (F1–F15, P1–P3, G1–G4, B1–B7), 29 killed.
- `bb ci` on the stack, once, under the lab lock:
  - Specs 51/0 and features 53/0.
  - features-slow failed **once**: subprocess 3 of 11, `integration.feature` "a valid token
    authenticates the remote command", a `--version` call, not the reconnect path.
  - It passed in subprocesses 1–2 of the same run, 5/5 in isolation on the stack and 5/5 on base.
  - A rerun of the slow tier alone: 11/11 subprocesses at 11/0.
  - Treat it as a flake and run `bb ci` again when implementing.
  - That scenario binds `http.host 0.0.0.0`; 127.0.0.1 would do.
- E2E with BEAN-1 (README §4), RED on base and GREEN on the stack:
  - **Restart during reconnect.** Base gave an `end_turn` with the wrong body, then a 96 s timeout. The stack gave the exact answer, and the second send worked.
  - **0.35 s cut.** Base timed out at 30 s and stored nothing. The stack reattached and answered 1.1 s after the link came back.
  - **5 s cut with a turn in progress.** Base restarted the command and gave an empty `end_turn`. The stack reattached and the answer arrived.
  The lab's check.sh run got 5 of 6 e2e runs as expected. In the sixth, `stack-turn5`, the seed turn failed before the drop (grok didn't echo it exactly). That probe passed when re-run alone. See the README's Check section.
- Compatibility (README §6): this proxy against server 129e4dc (no ack, 2 s grace) still
  delivers a prompt typed during a 0.35 s drop: answered 2.2 s after the link came back, about
  1.1 s slower than with the ack (`*attach-quiet-ms*`).
- The stack printed one `reconnecting (attempt N)` line per 250 ms retry: 38 lines in 13 s in
  the restart e2e. The polish below rate-limits them.

## Version

0.3.0 → **0.4.0** (behaviour change on reconnect, new JSON-RPC error responses, reads a
new start-ack field). Bump the `:isaac.cli-proxy` pin in isaac `modules.edn` (now c3c27ac).

## After this ships

- Page patch 05 (zane-chat-mobile) can go (cli-proxy-reconnect-v2: 17/17 probes held on
  v5-minus-05 with the proxy fix).
- The page should show "network blip · reconnecting" from the remote's `reconnecting` /
  `reattached` lines and hold its 10 s stall warning meanwhile (cli-grace-window go-further a).

## Polish (cli-reconnect-polish, `proxy-polish.diff`)

- **Rate-limited status lines.** `reconnect!` prints attempt 1, then at most one
  `reconnecting (attempt N)…` line every `RECONNECT-LOG-INTERVAL-MS` (2000), on the
  `*now-ms*` clock. When more than one attempt was needed it ends with one summary line,
  `isaac remote: reconnected after N attempts in X.Y s`. The give-up line now says
  `could not reconnect within Ns (K attempts)`. The `reattached` and `restarted` lines are
  unchanged. Live e2e (restart during reconnect): 38 attempts in 13.1 s print **7 lines + the
  summary**, where the stack printed 38.
- **`grace-ms` from attach-ack.** `try-reconnect-once!` returns the attach-ack's `grace-ms`.
  `await-exit-code!` uses it for the next drop: `(or (:grace-ms result) grace-ms)` on a
  reattach, and the fresh start-ack's value on a restart, as before. An attach-ack with no
  field (older server) keeps the current window.
- **Test config binds 127.0.0.1.** `features/integration.feature` had `http.host 0.0.0.0` in
  two scenarios ("rejects … without a valid token", "a valid token authenticates …"). Both are
  now 127.0.0.1. I sampled with lsof while the real-server scenarios ran, each server held
  1.5 s by a measurement-only step: 10 of 10 servers were seen, all on 127.0.0.1, none on a
  wildcard address. Nothing else under `features/` or `spec/` sets a host; the isaac-http
  default is 127.0.0.1 (`http.clj:28`).
- `features/remote.feature` "keeps reconnecting through a 30 s outage" asserted
  `reconnecting (attempt 7)`. Attempt 7 is no longer printed, so it now asserts attempt 1 and
  `reconnected after 7 attempts`.
- Handbook "Reconnect and stream resume" describes the lines, the summary and the attach-ack
  window.
- **Tests.**
  - New `reconnect_polish_spec` (7 examples) on a shared loopback stub,
    `spec/isaac/cli_proxy/outage_stub.clj`. Pre-polish: 4 failures; polish: 0. The 3 that pass
    on pre are the guards (no summary after one attempt, COMPAT window kept, COMPAT ack never
    shown).
  - `grace_retry.feature`: 4 new scenarios, 8 in all. Pre-polish: 3 failures (the COMPAT
    scenario passes); polish: 0.
  - The proxy specs touched by the stack plus this polish: 38/0. reconnect + grace_retry +
    remote features: 57/0.
- **Mutation:** 11 proxy mutants (L1–L8 lines, G1–G3 window), all killed.
- **"a valid token authenticates the remote command"** (the stack's one suite flake): 20/20 on
  the polished stack and 20/20 on base (988f083 + the 127.0.0.1 change), one subprocess each.
  Not reproduced; cause not established.
- **Full suite:** `bb ci` on stack + polish, once, under the lab lock: **exit 0**.
  - config-bypass-lint ok, lint-cli-host ok
  - specs 58/0, features 57/0
  - features-slow: 11 of 11 subprocesses at 11/0
  - lsof during the run: 79 new listeners, all 127.0.0.1


## Lab artifacts

Patches: experiments/cli-reconnect-stack/proxy-stack.diff then experiments/cli-reconnect-polish/proxy-polish.diff in ~/agents/zane-lab. Base 988f083 (isaac-cli-proxy main, verified unmoved 2026-12-21). Test servers already bind 127.0.0.1 (polish step). Approved by Micah 2026-12-21. Ships after the cli-server bean.

feature-baseline: isaac-cli-proxy 8c96d4eccc87cc2ca60776f687bbfc340721c367
feature-blob: isaac-cli-proxy features/reconnect.feature fc3b22da3a07d70cf9ae62f6678a988bec3aac98
feature-blob: isaac-cli-proxy features/grace_retry.feature f7ff6a53c815b288537dd913abec69026a7117ec

## Planner note (2026-12-22)

Baselined on isaac-cli-proxy 8c96d4e: `features/reconnect.feature` (14) and `features/grace_retry.feature` (8, includes the 4 polish scenarios), all `@wip`. NOT frozen, ride with the worker from proxy-polish.diff because they edit existing running scenarios: `features/remote.feature` ("keeps reconnecting through a 30 s outage": attempt 1 + "reconnected after 7 attempts") and the `features/integration.feature` host change to 127.0.0.1, plus the handbook. isaac-xi49 has landed; dispatched 2026-12-22.

## Implementation checkpoint and gate conflict (2026-12-22)

Proxy `0.4.0`, the approved reconnect stack and polish, and the handbook update are pushed on `isaac-cli-proxy:bean/isaac-n6hr` at `6e7f43e`. Specs-only red run on the baseline: 22 failures in 25 examples. Branch `bb ci` passed: both lints, 58 specs, 57 fast scenarios, and all 11 slow-suite subprocesses. Only `@wip` tags were removed from the two frozen features (22 scenarios); no baseline or acceptance lines were changed. The lab's live-model and mutation results were not rerun here.

The gate rejects both unfrozen edits explicitly assigned to the worker in the planner note:

```
isaac-n6hr bean-gate: FAIL (2) — isaac-cli-proxy @ HEAD 6e7f43e (branch bean/isaac-n6hr)
  FAIL isaac-cli-proxy features/integration.feature: worker diff 8c96d4e..6e7f43e edits a feature file the bean did not baseline
      -       | http.host       | 0.0.0.0   |
      +       | http.host       | 127.0.0.1 |
  FAIL isaac-cli-proxy features/remote.feature: worker diff 8c96d4e..6e7f43e edits a feature file the bean did not baseline
      -     And the stderr contains "reconnecting (attempt 7)"
      +     And the stderr contains "reconnecting (attempt 1)"
      +     And the stderr contains "reconnected after 7 attempts"
```

Temporarily restoring `features/remote.feature` from `origin/main` and running `bb features features/remote.feature:207` reproduced the conflict: the old assertion requires `reconnecting (attempt 7)`, which the requested rate limit suppresses. Restoring `features/integration.feature` would restore the two wildcard test binds, contrary to the approved polish. Both prescribed changes remain on the branch; no code landed and the registry pin is unchanged.

Planner action: land the two scenario edits on `isaac-cli-proxy` main as planner changes before redispatch (mark the updated remote scenario `@wip` and include it in the renewed baseline if needed to keep main green). Resume by reconciling the branch with those planner changes, running `bb ci` and `bb bean-gate verify isaac-n6hr`, then squash and update `isaac/modules.edn` to the landed proxy SHA.

## Planner resolution: gate conflict (2026-12-22)

The earlier planner note was wrong: the gate does not let a worker edit unbaselined scenarios. Both edits are now on isaac-cli-proxy main, and the bean is rebaselined below (newest lines in force).

- `features/integration.feature`: both hosts are 127.0.0.1 on main. Nothing left to do there.
- `features/remote.feature` "keeps reconnecting through a 30 s outage": updated text on main, `@wip`. Remove only the tag.
- Reconcile `bean/isaac-n6hr` (6e7f43e) with main, taking main's scenario text. Then run `bb ci` and `bb bean-gate verify isaac-n6hr`, land, and bump the pin in `modules.edn`.
- Status went in-progress → draft → todo only so baseline could run.

feature-baseline: isaac-cli-proxy 31bd4cca6880e959ee4f94de4abe26d7fbff14e7
feature-blob: isaac-cli-proxy features/reconnect.feature fc3b22da3a07d70cf9ae62f6678a988bec3aac98
feature-blob: isaac-cli-proxy features/grace_retry.feature f7ff6a53c815b288537dd913abec69026a7117ec
feature-blob: isaac-cli-proxy features/remote.feature e559ca2fcd96be9d8a05a6202d4e728af2b02439 208

## Landed on main (2026-12-22)

The planner's updated baseline is in force. The final proxy feature diff only
removes 23 `@wip` tags across reconnect, grace retry, and remote. The two
loopback integration binds are unchanged from the planner's main commit.

Proxy `bb ci` passed both lints, all 58 specs, 57 fast scenarios, and all 11
slow-suite subprocesses (11 scenarios each). Isaac registry `bb ci` passed
79 specs. The bean gate passed on the reconciled branch and the proxy squash
commit. Live-model and mutation probes were not rerun.

main-sha: isaac-cli-proxy eb2572d191fb16ade178bac00fc5718df5510704

main-sha: isaac 10dcb748230ea3fc18e87e1defd9ce2e43b298cd
