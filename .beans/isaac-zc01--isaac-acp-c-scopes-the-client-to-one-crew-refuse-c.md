---
# isaac-zc01
title: 'isaac-acp: -c scopes the client to one crew (refuse cross-crew load/prompt/cancel/attach, unknown crew)'
status: todo
type: bug
priority: normal
created_at: 2026-12-21T16:41:55Z
updated_at: 2026-12-21T16:41:55Z
---

Approved by Micah 2026-12-21 (lab triage decision 8): ship the crew-scope refusal ALONE. Mid-turn relocation work is explicitly out of scope.

## Problem
`isaac acp -c zane` can load, prompt, cancel and attach to sessions owned by another crew (e.g. main); the turn runs as the session's crew. Only `session/new {name}` refuses today. Finding: zane-lab security/acp-crew-scope-bypass.md (medium).

## Acceptance
- With explicit `-c X`, session/load, session/prompt, session/cancel (request and notification) and `-s <id>` attach refuse sessions owned by another crew: JSON-RPC -32602 `session S belongs to crew C, not X`; log `:acp/crew-refused` (warn). A refused cancel notification gets no response.
- `-c <unknown crew>` on session/new returns -32602 `unknown crew: <name>` and persists no session.
- Without `-c`, behavior is unchanged (spec pins it). `--with-crew` and name aliases cannot widen scope. Legacy sessions with no crew are not refused.
- Specs: cli_crew_scope_spec (RED on main without the fix, GREEN with), cli_multisession_spec, server_spec; full `bb ci` green.

## Not in this bean
Relocation races (a session relocated to another crew mid-turn delivering to the former crew's attachment). Lab verdict: not proven safe. Leave for a later bean; do not port agent.patch.

## Lab artifacts (~/agents/zane-lab/experiments)
- acp-crew-load-v3/acp.patch: applies to isaac-acp main 066553b (verified unmoved 2026-12-21). Take only the refusal and unknown-crew parts. Check whether it needs agent.patch; if so, drop that dependency or report.
- acp-crew-load/BEAN.md: original design and tables.
- v3 ran only focused specs (ACP 35/0); full bb ci was never run, so the worker must run it.
