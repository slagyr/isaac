---
# isaac-bffk
title: 'isaac-agent: a user message can carry attachments (images to the model, other files as readable paths)'
status: in-progress
type: feature
priority: high
tags:
    - agent
    - attachments
    - unverified
created_at: 2026-12-12T05:07:11Z
updated_at: 2026-12-12T05:22:41Z
---

Repo: **isaac-agent**. Companion bean in isaac-lido sends these attachments; both deploy together.

## Want
A user message can carry files. Comms (Lido first) pass them to `agent/dispatch!`. The crew sees images as images and other files as paths it can read.

- **`dispatch!` input:** takes an optional `:attachments` vector. Each item is `{:path "/abs/path" :name "screenshot.png" :media-type "image/png" :bytes 1057467}`. The file is already on disk under the session's folder; the comm saved it.
- **Transcript:** the user message stores the attachments as references (`:attachments [{:path :name :media-type :bytes}]`) next to its text. It never stores base64. Transcripts stay small, and history can show what was attached.
- **Prompt:** when the prompt is built, each attachment on a user message is rendered.
  - **Images** (`image/png`, `image/jpeg`, `image/gif`, `image/webp`) that the provider can take are read from disk and sent as image content in that user message. Reuse the per-provider image formatting the file tool's image follow-up already has (`llm/followup.clj`, messages/responses/openai/ollama APIs).
  - **Everything else, or an image the provider can't take:** a line in the message text, `[attached: <name>, <media-type>, <bytes> bytes, at <path>]`, so the crew can `fs__read` it.
  - A missing file becomes `[attachment missing: <name>]`, not an error.
- **Limits:** an image over 10 MB is sent as the text line instead.
- **Out of scope:** comm-specific upload (the Lido bean), and attachments on assistant messages.

## Acceptance
- **A feature scenario** (`features/` in isaac-agent, grover provider) shows:
  - a dispatched message with one image and one PDF attachment produces a request whose user message has the image content block and the `[attached: …]` line for the PDF;
  - the stored transcript entry keeps both as references, with no base64.
- **Unit specs:** the missing-file line, the 10 MB fallback, and a provider without image support.
- `bb ci` green.

## Ungated
New capability; the worker writes the scenario. Verification is by reviewer.

## Work note (2026-12-12)

Done: implemented `dispatch!` attachment references through charge/turn/transcript and prompt rendering for Anthropic, OpenAI, Responses and Ollama; feature `features/session/attachments.feature` verifies the Grover Anthropic request and reference-only transcript. Unit specs cover missing file, >10 MB and vision-disabled fallbacks. `bb ci` green (2380 specs, 1049 features; one existing pending). Implementation commit on `isaac-agent` branch `bean/isaac-bffk`: `16493d0`. Gate exit 2 (`no feature-baseline`), so left in-progress + unverified.
Next: reviewer verifies and lands implementation. Resume at `src/isaac/agent/llm/prompt/builder.clj:51` for attachment rendering, or run `bb ci` in `isaac-agent-bffk`.
