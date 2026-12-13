---
# isaac-stf9
title: 'isaac-mcp: the module reports its servers that are not connected'
status: in-progress
type: feature
priority: normal
tags:
    - mcp
created_at: 2026-12-13T17:58:48Z
updated_at: 2026-12-13T18:42:08Z
parent: isaac-s264
blocked_by:
    - isaac-mkc3
---

Repo: **isaac-mcp**. Second of three beans split from isaac-s264. Needs isaac-mkc3 (isaac-agent) landed first.

## Why

See isaac-s264 and isaac-mkc3. The agent now asks each tool provider which of its tool namespaces are configured and not usable, and tells the crew. This module owns the namespaces of the servers in `:mcp` config, so it must answer.

## Change

- Move the isaac-agent pin (and the agent-spec pins beside it) to the sha where isaac-mkc3 landed on main, or later.
- The module's entry in the `:isaac.agent/tool-providers` berth gains `:unavailable` (the shape isaac-mkc3 defines). It returns the ids of the configured servers that have no connected client right now: a server whose connect failed, one held after repeated failures, and one whose connect is still in flight. A connected server is not reported. A server removed from config is not reported.
- It reads the runtime's state only. It never waits on a connect and never starts one (isaac-aswr stands: a turn never waits on a tool server).
- The existing `:mcp/connect-failed` and `:mcp/connect-held` log lines stay as they are.

## Acceptance

- [ ] The scenario "a turn is told that a lens server it may use is down" in `features/turn.feature` passes with `@wip` removed, against the moved agent pin.
- [ ] Specs: a failed server, a held server and a pending server are each reported; a connected server and a server no longer in config are not.
- [ ] Existing features pass unchanged against the moved pin. `bb ci` green.

feature-baseline: isaac-mcp 95cea40048a31a345050404d374272f055690df4
feature-blob: isaac-mcp features/turn.feature 88b2de0bf332c70052fb4c23ee15d50b19b1b9c1 85

## Planner note (2026-12-13)

isaac-mkc3 landed on isaac-agent main at `4f448ff41d31a52ac1df6f79b40da8a04ccace59`: move the agent pins to that sha or later. What it added, by name: the `:unavailable` key on an `:isaac.agent/tool-providers` entry (a symbol; the function is called with no arguments, or with the module index if it does not take zero), `isaac.agent.tool.registry/unavailable-namespaces`, the turn result key `:unavailable-tool-servers`, the public `isaac.agent.attention/maybe-notify!` (cfg, throttle-key, content), and the step `Given the tool server {name:string} is unavailable` in the shared session steps.

## Work checkpoint (2026-12-13)

Done: module reports configured, disconnected MCP ids read-only via :unavailable; specs cover failed, held, pending, connected, removed; agent pinned to 4f448ff, foundation to compatible 8658ba9, ACP feature dependency updated. Target turn scenario passes; focused specs pass; implementation committed/pushed as isaac-mcp bean/isaac-stf9 1595977, gate PASS.

Next: bb ci remains RED: features/catalog.feature:26 lacks lens__extra on second prompt (even isolated); other catalog scenario intermittently yields no tools. Investigate why growth tool call is not made under newer agent (start at src/isaac/tool/mcp/runtime.clj:82 and features/catalog.feature:26); also rerun whole bb ci, rebase, gate and land only on green.
