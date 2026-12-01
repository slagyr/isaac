---
# isaac-yrua
title: Claude Code gets each tool once, and a tool call it rejects is logged
status: completed
type: bug
priority: high
created_at: 2026-12-01T18:24:22Z
updated_at: 2026-12-01T20:14:25Z
---

Micah, 2026-12-01: "They should only be listed once each." Remove the duplicate tool list from the Claude Code system prompt, and log every tool call Claude Code rejects before it reaches Isaac.

## Why

**Duplicate list (confirmed).** On a driven turn the model gets every tool twice:
- over MCP, from the turn's listener. Claude Code registers each as `mcp__isaac__<name>`; that is the only callable name. The prefix is Claude Code's and cannot be turned off (checked with a stub server on 2.1.333, including `CLAUDE_AGENT_SDK_MCP_NO_PREFIX=1`).
- in the system prompt, as JSON under `## Tools` with bare names (`tool-defs-text` in `src/isaac/provider/claude_code/api/claude_cli.clj`, present since 597c818). With 92 tools this is a large block repeated on every request.

**Lost calls (cause unknown).** On skiff, 2026-12-01, in a group-chat session: 92 tools listed and connected, the model made 1 tool call, Isaac executed 0, and the model told the user it had no shell tool. Nothing records what was called or why it failed. `:turn/model-response-summary` shows `tool-calls-count` != `executed-tools-count` on:
- skiff (836ee0d): 32 of 123 claude-code turns that made calls since 2026-11-01
- zanebot (cc2e5c4, 0.3.0): 105 of 604 since 2026-11-17

The duplicate list is NOT proven to be the cause: 12 test runs (Sonnet, 92 stub tools, with and without the list) produced no wrong names. Other candidates: bad arguments rejected by Claude Code's schema check; a wrong name; or the two counts not measuring the same thing. The logging is what will tell us.

## The change

1. `build-system-prompt` no longer includes tool definitions. Delete `tool-defs-text`. The MCP `tools/list` answer is unchanged. Isaac's own names (transcript, log, config) stay unprefixed.
2. When the stream shows a `tool_use` whose result is an error and the call never reached the turn's MCP listener, log one `:claude/tool-call-rejected` at warn with:
   - `:provider "claude"`
   - `:tool`: the name exactly as the model sent it. Do NOT strip `mcp__isaac__`; whether the prefix was there is the question.
   - `:reason`: `:unknown-tool` ("No such tool available"), `:invalid-input` ("InputValidationError"), else `:other`
   Never log the arguments, the result text or the CLI's error text (they can carry message content, which must not be in logs).
   A call that reached Isaac and failed there is not a rejection and logs nothing new. Claude Code sends the `tool_use` id in `params._meta["claudecode/toolUseId"]` on `tools/call`; that is one way to tell the two apart. Do not rely on it alone, since the older CLI 2.1.284 was not checked for it.
3. The fake Claude Code needs a `rejected_tool_use` script kind: an assistant `tool_use` plus a `tool_result` with `is_error`, not dispatched to the tool fn.
4. Update the handbook chapter (`resources/isaac/provider/claude_code/handbook.md`): a troubleshooting entry for `:claude/tool-call-rejected` and what each reason means.

## Not in this bean

- Fixing whatever the log turns out to show.
- A rejected call in the transcript.

## Acceptance

- `bb ci` in isaac-claude-code passes; the bean's four scenarios no longer carry `@wip`.
- A unit spec proves that the `--system-prompt` argument contains no tool definition when the request has tools, and that a rejection's log entry holds no argument or error text.
- The handbook chapter covers `:claude/tool-call-rejected`.

feature-baseline: isaac-claude-code a2976e261a4e65e1451e083be4471e1280481baf
feature-blob: isaac-claude-code features/llm/api/claude_driver.feature 66bf195447b1d06c7adf6bac406ad0511b698e27 865,875,887,899

## Implementation notes (2026-12-01)

Removed tool definitions from the system prompt; MCP tools/list remains unchanged. The per-turn MCP route records calls by Claude tool-use id (and name for older clients); rejected error results are logged at warn without arguments or error text. Fake CLI supports rejected_tool_use and the handbook documents all three classifications. `bb ci` in isaac-claude-code: 122 specs (3 opt-in real pending), 80 features, zero failures. `bb bean-gate verify isaac-yrua --dir isaac-claude-code=../isaac-claude-code-yrua-land`: PASS on the squash commit.

## Landed on main (2026-12-01)

main-sha: isaac-claude-code 71c09cf28b7d1128a8bf56a70f895747665bc211

## Note (2026-12-01, Micah approved)

The scenario "the system prompt does not repeat the tools that MCP lists" and its unit spec were removed from isaac-claude-code after landing: they tested for the lack of something. The first half of the unit-spec Acceptance line was a one-time check and passed at 71c09cf. The three rejection-log scenarios stay.
