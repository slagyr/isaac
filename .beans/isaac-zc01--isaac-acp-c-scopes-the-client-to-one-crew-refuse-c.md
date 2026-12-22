---
# isaac-zc01
title: 'isaac-acp: -c scopes the client to one crew (refuse cross-crew load/prompt/cancel/attach, unknown crew)'
status: in-progress
type: bug
priority: normal
created_at: 2026-12-21T16:41:55Z
updated_at: 2026-12-22T16:34:30Z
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

## Acceptance correction (2026-12-22, Micah: follow the patch)

Supersedes the Acceptance bullets above where they differ.

- A scoped refusal reads `session not found: S` (-32602). It names neither the owning crew nor that the id exists; the `:acp/crew-refused` warn log records both.
- A refused `session/cancel` does nothing and answers like a cancel of a missing session: null result for the request form, no response for the notification form.
- A session with no crew IS refused to a scoped client (fail closed). Spec-only: the file session store nests sessions by crew, so no scenario sets this up (see `cli_crew_scope_review_spec` in the lab patch).
- Scenarios: `isaac-acp` `features/comm/acp/crew_scope.feature`.

## Worker notes

- acp.patch applies to isaac-acp 066553b. Its `attach-live-session!` passes a `scope` argument to `comm-registry/attach-session!`; that arity exists only with agent.patch. Drop the argument and keep agent untouched.
- Planner run with the whole acp.patch: the 8 scenarios pass 8/0. On unpatched main, 7 fail and the unscoped pin passes.

feature-baseline: isaac-acp 10a3ac69669a297290ba59c3e8a455c91ee77375
feature-blob: isaac-acp features/comm/acp/crew_scope.feature a5cb42b45ecfeb062a1bc3836194701aa29d7fd8


## Implementation checkpoint

- Confirmed RED on the baselined main: crew-scope scenarios 8 examples/7 failures; crew-scope specs 11 examples/9 failures.
- ACP-only checkpoint: `isaac-acp` branch `bean/isaac-zc01` at `060ac60`. Crew-scope scenarios (8/0), crew-scope specs (11/0), and multisession specs (4/0) green. No agent changes or dependency pins needed.
- Next: finish server/CLI regression verification, run full `bb ci` in the ACP worktree, then `bb bean-gate verify isaac-zc01 --dir isaac-acp=../isaac-acp-zc01` from the beans repo.


## Landed on main (2026-12-22)

main-sha: isaac-acp e06772161b6571b34f708fd9eaa5e20ebb52befd

- Rebased `bb ci`: 127 specs and 84 scenarios, zero failures. Bean gate passed on both the branch and the squash commit.
- Scoped refusals use missing-session responses without exposing crew ownership. Cancel requests return null and notifications stay silent. Unknown crews cannot create a session. Without `-c`, session behavior is unchanged. Mid-turn relocation and agent changes were not included.
