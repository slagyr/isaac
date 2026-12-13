---
# isaac-s264
title: A turn is told when a tool server it may use is down, and a scheduled run records it as degraded
status: completed
type: epic
priority: normal
tags:
    - mcp
    - cron
    - agent
created_at: 2026-12-13T04:10:20Z
updated_at: 2026-12-13T22:40:24Z
---

Repos: **isaac-mcp**, **isaac-agent**, **isaac-cron** (to be split into one bean per repo once the design is agreed).

## Why

When a configured tool server is not connected, its tools are left out of the turn (isaac-mcp `features/turn.feature`, "a dead lens server is not offered even when allowed") and one `:mcp/connect-failed` line is logged. Nothing tells the crew. A scheduled job whose prompt depends on those tools then runs, cannot do the work, writes a report without it, and the job records `succeeded`. On the skiff a morning report ran for days without its issue-tracker tools before anyone noticed.

The ruling of 2026-09-25 stands: a turn never waits on a tool server (isaac-aswr). This is about saying so, not about waiting.

## Proposal (planner's draft; status and attention agreed, see Decided)

1. **The turn is told.** When a turn starts and a configured server whose tools the crew is allowed is not connected, the current turn's trusted block names it: "Tool server lens is unavailable this turn; its tools are not offered." The crew can then say so in its reply instead of working around it silently. Current turn only, never stored.
2. **The turn record says so.** The finished turn carries the list of allowed-but-unavailable servers, so whoever started the turn can read it.
3. **Cron marks the run.** A job whose turn ran with an unavailable server records `last-status degraded` with the server names; `cron list` shows it. A later clean run clears it, like a failure does today (isaac-7ngj).

## Decided (Micah, 2026-12-13)

- `degraded` is a third status beside `succeeded` and `failed`.
- A degraded scheduled run also raises attention, the way a failed delivery does.

## To decide (planner)

- Every turn, or only turns whose crew is allowed that server's tools (proposed: only those)?
- Does the note belong to isaac-mcp through a general "module adds a line to the trusted block" hook in isaac-agent, or is it built into the agent's tool catalog?

## Needs before dispatch

The answers above, then scenarios per repo. New steps are likely (asserting the trusted block from a module's contribution; a cron record with a degraded status), which need Micah's approval.

## Done (2026-12-13)

Split into three beans, all landed on main: isaac-mkc3 (isaac-agent 4f448ff), isaac-stf9 (isaac-mcp 25bb344), isaac-qcvp (isaac-cron e3b0955). Not released and not deployed: they wait for the next deploy train with a release of each.
