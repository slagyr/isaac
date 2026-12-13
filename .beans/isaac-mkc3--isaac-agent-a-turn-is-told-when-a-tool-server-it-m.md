---
# isaac-mkc3
title: 'isaac-agent: a turn is told when a tool server it may use is down'
status: in-progress
type: feature
priority: normal
tags:
    - agent
    - mcp
created_at: 2026-12-13T17:56:10Z
updated_at: 2026-12-13T17:57:34Z
parent: isaac-s264
---

Repo: **isaac-agent**. First of three beans split from isaac-s264 (the others: isaac-mcp, isaac-cron).

## Why

When a tool server a crew may use is not connected, its tools are left out of the turn and nothing tells the crew. A scheduled job that depends on those tools runs, reports without them, and records success. On the skiff a morning report ran for days without its issue-tracker tools before anyone noticed. A turn never waits on a tool server (isaac-aswr, 2026-09-25); this is about saying so, not about waiting.

Decided 2026-12-13: the crew is told; a scheduled run records `degraded` and raises attention (the cron bean).

## Change

- **Providers say what is down.** An entry in the `:isaac.agent/tool-providers` berth may carry `:unavailable` beside `:ensure!`: a symbol for a function of no arguments (or the module index, as `ensure!` takes) that returns the tool namespaces this provider owns that are configured and not usable now, e.g. `["lens"]`. A provider without it reports nothing. A provider that throws is logged (`:tool/provider-failed`) and reports nothing.
- **The turn is told.** When a turn starts, the agent asks the providers and keeps the namespaces whose tools this turn's crew would be allowed (the same cascade as `allowed-tool-names`: global and crew allow and deny, `:all` included). For each, the current turn's trusted block (the one tagged with the nonce) carries a line: `Tool server <ns> is unavailable this turn; its tools are not offered.` Several servers, several lines, in name order. The line is current-turn framing like guidance: it is never stored in the transcript and never replayed. It appears whether or not the turn has guidance or a verified sender.
- **The finished turn says so.** The turn result carries `:unavailable-tool-servers` (a vector of namespace strings, in name order) when there are any, and the key is absent when there are none. A `:turn/tool-servers-unavailable` warn log line names the session and the servers.
- **A crew not allowed that namespace is told nothing** and its result carries no key. Cover this and "never stored" in specs, not scenarios.
- **Attention for other modules.** `isaac.agent.attention` gains one public function a module can call to post an attention notice with its own content and a throttle key (one notice per key per hour, the repost carrying how many it swallowed, the way provider attention works). The cron bean uses it. Keep `enqueue-attention!` private.
- **The new step.** `Given the tool server {name:string} is unavailable`, in the shared session steps (Micah approved it 2026-12-13, verbatim). It registers a test tool provider that reports that namespace unavailable, and is cleaned up between scenarios. isaac-cron reuses it.

## Acceptance

- [ ] The scenario "a turn is told when a tool server it may use is down" in `features/turn/tool_servers.feature` passes with `@wip` removed.
- [ ] Specs: a crew not allowed the namespace gets no line and no result key; the line is not in the stored transcript and not in the next turn's request once the server is back; `:all` allow counts; a deny on the namespace wins; two servers give two lines in name order.
- [ ] Spec: the public attention function posts once per throttle key per hour.
- [ ] Existing features pass unchanged. `bb ci` green.

feature-baseline: isaac-agent 17af8ccee9c4857922476c2b0fae5232f535f369
feature-blob: isaac-agent features/turn/tool_servers.feature 045544779b560828c83d92648a7c68ec81f202f1 23

## Work checkpoint (2026-12-13)

Done: provider unavailability reporting, policy filtering, nonce-tagged turn framing, result/log, shared Given step and throttled module attention; scenario passes. Initial change landed on isaac-agent main as 3850c4dbff55a85dc2cc001943b506f7924321cf. Follow-up index-arity provider fix committed/pushed on bean/isaac-mkc3 as 5a14e09.
Next: bb ci is red solely at pre-existing timing-sensitive `spec/isaac/agent/session/store/sidecar_impl_spec.clj:244` (two thousand sessions under one second); rerun focused perf and full suite, gate then land index-arity patch and record final main-sha.

## Landed on main (2026-12-13)

main-sha: isaac-agent 4f448ff41d31a52ac1df6f79b40da8a04ccace59

Verification: `bb ci` passed on initial landing (2428 specs, 1071 feature examples; one existing pending); index-arity follow-up passed full `bb spec` (2429 examples), and gate passed on final main commit.
