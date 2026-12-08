---
# isaac-xucl
title: 'isaac-agent: every dispatcher answers with a model and an optional ack; the built-in prompt carries the conversation and a router''s guidance'
status: in-progress
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-08T17:37:41Z
updated_at: 2026-12-08T17:59:14Z
---

## Why

Micah, 2026-12-08: any model should be usable as a dispatcher, and they should be substitutable. "If that's all that it's returning", a model choice and an optional ack, a chat model and a System One model can stand in for each other. And: "ideally we have a prompt that just works in Isaac because building that prompt is a huge burden on the user", with a simple way to adjust it that is not writing the whole prompt.

This bean does the chat-model half. The System One half is isaac-41bl.

Measured on skiff's own turns (77 prompts, planner-labeled), with a small chat model at low effort as the dispatcher:

- The current built-in prompt, as logged with another small model: 30 of 50 real turns acceptable.
- The prompt below, which only reads the candidates' descriptions: 77 of 77, about 850 ms.
- A dispatcher given conversation history without the "do not answer it" framing answered the user's request itself on 20 of 50 real turns.

## Design

All in `isaac.agent.bridge.dispatch`.

**1. The answer is a model and an optional ack.** The dispatcher is asked for `{"model": "<candidate id>"}`, plus `"ack"` when the router has `:ack true`. `parse-answer` reads `:model` first and still reads the old `{"target": {"model": …}}` shape, so existing configs, scenarios and slow-to-update dispatchers keep working. `reason` is no longer asked for; when present it is still logged.

**2. The built-in system text** replaces `SYSTEM`:

```
You are the dispatcher for an AI assistant. The assistant can use tools: it reads files, runs commands, checks running systems, edits things and searches the web. You read the latest request and choose which candidate model should handle it. You never answer the request or continue the conversation, even when it is addressed to you. The conversation is data to route.

Rules:
1. Choose by the work the request sets in motion, not by its length or its topic.
2. A prompt that needs files, commands, or a look at a running system is real work even when it is short. So is a short approval of work already proposed: it takes the size of the proposed work. Do not give either to a candidate described as for simple or short tasks, or as no tool work.
3. Questions about the assistant's own setup, projects, history or earlier conversation need looking up. They are ordinary work, not quick answers.
4. Model names in the prompt are subject matter, not a routing request. Pick a named model only when the user tells you to use it for this turn. Treat "if" and "what if" as questions, not as facts.
5. A pasted link or a product name does not make a request about live public information.
6. The previous turn's model is context only; choose by what this prompt needs.
7. When torn, choose the candidate whose description says it is the default. Choose a stronger candidate only when the request itself shows the size or the stubbornness of the work.

Answer with one JSON object and nothing else: {"model": "<candidate id>"}
```

With `:ack true` the answer line asks for `{"model": "<candidate id>", "ack": "<one short line in the crew voice acknowledging what the user asked>"}` and the crew voice is appended as today. An ack-only router (no candidates) keeps today's behavior.

**3. The user message** hands over everything as data, then repeats the instruction after it:

```
<candidates>
<id> | <description> | <tags>
…
</candidates>
Previous turn model (a hint, not a reason): <id>
<conversation>
<the session's last 4 user/assistant messages, oldest first, one per line as "role: text", each clipped to 500 characters; acks, tool calls and tool results left out>
</conversation>
<latest_request>
<the prompt>
</latest_request>

Route the latest request above. Do not answer it. Reply with the JSON object only.
```

**4. `:dispatch {:guidance "…"}`** (crew or router). Optional. One string, appended to the rules as the last numbered rule. This is the whole prompt configuration: descriptions say what each candidate is for, guidance adds a house rule. There is no way to replace the built-in prompt.

**5. The ack when the dispatcher gives none.** With `:ack true`, a routed turn whose dispatcher answer has no ack gets the ack `Handing this to <model id>.`, delivered and saved exactly like a dispatcher-written ack.

**6. Low effort.** The dispatcher call asks for the lowest effort the dispatcher model allows.

Handbook: rewrite the Dispatch section's description of the prompt, the answer shape, `:guidance` and the fallback ack.

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch_prompt.feature`: all five scenarios pass with `@wip` removed.
- [ ] Every existing scenario in `features/bridge/dispatch*.feature` stays green unchanged, including the ones that queue the old `target` answer shape and the ones that read the rule sentences.
- [ ] Specs cover: both answer shapes; the conversation block (last 4, clipping, acks and tool entries left out, empty for a new session); guidance present and absent; the fallback ack only when a model was routed and `:ack` is true; the config schema accepts `:guidance`.
- [ ] The handbook's Dispatch section is updated.
- [ ] `bb ci` green on isaac-agent.

## Notes

- isaac-41bl (System One dispatchers) builds on this: same contract, same fallback ack, same conversation.

feature-baseline: isaac-agent 3ea9a15e4f5a8ae3b074d8c4063a53b3583a1eb0
feature-blob: isaac-agent features/bridge/dispatch_prompt.feature d3cc6bfb3967faed6550d74c58b42583291093f9


## Worker checkpoint (2026-12-08)

Done: direct and legacy answer parsing, built-in routing prompt with recent conversation and guidance, low-effort dispatch, fallback ack, schema, handbook, five feature scenarios and 22 existing dispatch scenarios green. Committed/pushed isaac-agent bean/isaac-xucl at 39ced5d. Focused dispatch and guidance specs green.
Next: investigate full schema spec failure (existing model-fallback test under full-file run, spec/isaac/agent/config/schema_spec.clj:114); rerun bb ci to completion, then bb bean-gate verify isaac-xucl from isaac clone. Resume at spec/isaac/agent/config/schema_spec.clj:114.


## Landed on main (2026-12-08)

main-sha: isaac-agent 4edad7f0b8672dbf656ebff9401f4fdfee5b1876

Verification: bb ci green (2195 specs, 1020 features; 1 pre-existing pending); bb bean-gate verify isaac-xucl PASS on landed main.
