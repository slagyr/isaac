---
# isaac-etqx
title: 'isaac-claude-code: a weekly limit is a wall, so the turn uses the crew''s fallback models'
status: in-progress
type: feature
priority: normal
tags:
    - claude
created_at: 2026-12-14T19:37:49Z
updated_at: 2026-12-14T19:54:00Z
---

A Claude turn that has hit its weekly limit is labeled `:mcp-unavailable` and retried on the same model. Observed on zanebot 2026-12-14, Lido sessions with Zane (`lido-6ba89b43`, `lido-e10e9503`): the CLI returned "You've hit your weekly limit · resets 2am (America/Phoenix)", MCP was connected (`:claude/mcp-status` server `isaac` status `connected`), and the turn suspended and resumed on `micah-claude` until the markers were cancelled.

`:mcp-unavailable` is the catch-all in `claude_cli.clj` for a driven CLI result that is an error and did not match `cli-weather`. `limit-failure-re` matches "session limit", "usage limit", and "rate limit". "weekly limit" matches none of those, so `cli-weather` returns nil and the catch-all names the result `:mcp-unavailable`. The message text is kept. MCP did not fail.

A `:wall` is in `provider-wall/fallback-reasons`, so the turn walks the crew's `:model-fallback` (`gpt-sol`, then `grok-4-7` for Zane) before it suspends. `:mcp-unavailable` is not in that set, so the same Claude model is retried until the window resets.

Micah, 2026-12-14: this is a wall, same as "You've hit your session limit". When Claude cannot take the turn, the crew's fallback models run. The usage-cache refresh is a separate path and does not excuse skipping the fallback.

## Decisions (2026-12-14, Micah)

- "You've hit your weekly limit …" is a usage wall (`:reason :wall`), the same classification as the existing session-limit scenarios in `features/llm/api/claude_driver.feature`.
- The turn then uses the crew's `:model-fallback` before suspending. Zane's model stays `micah-opus`.
- The `:mcp-unavailable` label stays the catch-all for a real MCP failure. A weekly limit must not use it.

## Out of scope

- The dispatcher reading `~/.isaac/cache/quota/micah-claude.edn` before it chooses. The background refresh already starts when the held report is missing. This bean is the path after Claude has already been called and refused the turn.

## Acceptance

- [ ] `isaac-claude-code` `features/llm/api/claude_driver.feature`: "a weekly limit is a wall, not an MCP outage" passes with `@wip` removed. The sentence is "You've hit your weekly limit · resets 2am (America/Phoenix)". The marker reason is `:wall`. The CLI runs once. The other scenarios stay green.
- [ ] A `:wall` already walks the crew's `:model-fallback` (`features/llm/model_fallback.feature` in isaac-agent). This bean does not add a second model to the Claude driver feature.

feature-baseline: isaac-claude-code 6d5c4161769d0643935f3e3d442ff821282f9689
feature-blob: isaac-claude-code features/llm/api/claude_driver.feature 55645653a7c38f5242f2e8b28fedf9ba39cda7b2 208

## Landed on main (2026-12-14)

main-sha: isaac-claude-code 6028f0cf0f8468333ce12e1f20a2546b5ae9faa5

Weekly-limit scenario: red as :mcp-unavailable before fix; green as :wall afterward (1 example, 6 assertions). `bb ci` green after rebase: 121 specs, 80 features, zero failures (3 opt-in real smoke pending). `bb bean-gate verify isaac-etqx` PASS on the squash commit.
