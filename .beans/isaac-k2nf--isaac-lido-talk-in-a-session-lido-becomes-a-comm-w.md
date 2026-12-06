---
# isaac-k2nf
title: 'isaac-lido: talk in a session — Lido becomes a comm with a live event stream'
status: in-progress
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-05T23:35:58Z
updated_at: 2026-12-06T00:09:27Z
blocked_by:
    - isaac-hl3e
---

## Why

Lido's third slice: talking. Lido becomes an Isaac comm, so a message typed on the page starts a turn and the crew's reply streams back.

Decisions (2026-12-05, Micah): Lido is a comm (not an ACP client); one event stream per page; Lido may send into any session, including one another comm started, and that turn's reply goes to Lido; turns started elsewhere are not streamed live for now: the page reloads the open session when a turn ends or the tab regains focus.

## Design

**The comm (`src/isaac/lido/comm.clj`):**
- Contribute `:isaac.agent/comm {:lido {:namespace isaac.lido.comm}}` and the `isaac.agent.comm.factory/create` method for `:lido`. A state-only deftype extended with `(merge comm/defaults {...})`, never inline (isaac-acp's `AcpComm` is the shape to copy).
- Turn events become JSON events with `"type"` and `"session"`: `turn-start`; `chatter` (`"text"`: each delta, via `isaac.agent.comm.render/chunk-text`); `tool-call` and `tool-result` (`"tool"`: the tool name only, no arguments or output yet); `reply` (`"text"`); `turn-end`; `error` (`"text"`: the failure message, from `on-turn-end` with an error result). Aside and reckoning events are not sent yet.
- `send!` (queued, out-of-band records such as a hail or cron message aimed at Lido) publishes a `reply` event for the record's session and returns `{:ok true}`; with no page connected it still returns `{:ok true}`, since the transcript holds the message. Make sure the delivery worker can find the Lido comm for records with `:comm :lido`; if that needs a `comms` slot in config, say so in the handbook.

**Sending:** `POST /lido/api/sessions/:id/messages` with `{"text"}` (`:scope :lido`). A missing session answers 404; blank text answers 400 `{"error": "a message needs text"}`. Otherwise start the turn with `isaac.agent.api/dispatch!` (`:session-key`, `:input`, `:crew` from the session, `:origin {:kind :lido}`, `:comm` the Lido comm) without waiting for it, and answer 202 `{"session": id}`.

**The stream:** `GET /lido/api/events` (`:scope :lido`) holds the response open (http-kit async channel) and writes one JSON event per line (`application/x-ndjson`), plus `{"type":"heartbeat"}` every 15 seconds. Every connected page gets every event; a closed connection is dropped from the fan-out.

**New feature steps (`feature-steps/isaac/lido/`):** `the client opens the Lido event stream` (connects to the started server's `/lido/api/events` and collects parsed events in the background until the scenario ends) and `the Lido event stream delivers:` (the table's rows arrive in order as a subsequence of the collected events, waiting up to 5 seconds; each column names an event key; a blank cell matches any value).

**Page:**
- The composer is enabled while a session is open. Sending posts the text, shows it at once as the user's message, and marks the session busy.
- Chatter grows a pending assistant message; tool calls show as small chips with the tool name; `reply` settles the message; `turn-end` clears busy; `error` shows the message in the conversation.
- The page reads the stream with `fetch` and the bearer token (Scittle interop with the response body reader). When the stream drops it reconnects with backoff and reloads the open session.
- When a `turn-end` arrives for the open session from a turn the page didn't start, or the tab regains focus, reload the open session's conversation.

**Handbook:** a "Talking" section: what happens when you send, the event types, sending into another comm's session (the reply comes to Lido, not that comm), what is not live yet (turns started elsewhere show after they end), and troubleshooting (no reply: check the stream is connected in the browser's network panel; a 404 when sending).

## Acceptance

- [ ] `isaac-lido` `features/messages.feature`: all four scenarios pass with `@wip` removed. The other features stay green.
- [ ] Specs cover the comm's event mapping (including `chatter` and `error`) and `send!`.
- [ ] `bb browser-spec` covers: sending shows the user's message and enables busy; streamed chatter grows the reply and `reply` settles it; a tool-call chip appears; a dropped stream reconnects.
- [ ] `bb ci` green on isaac-lido.
- [ ] The handbook chapter has the Talking section.

## Work note (2026-12-05)

Done: comm, routes, stream, composer, browser coverage pushed. `bb features features/messages.feature` green (4 scenarios), `bb spec` green (59), `bb browser-spec` green (41). Next: finish handbook Talking section at `resources/isaac/lido/handbook.md:5`; improve browser reconnect assertion, run `bb ci`, gate and land. The feature step harness uses a socket reader with daemon thread to avoid blocking the test JVM at shutdown.

## Landed on main (2026-12-05)

main-sha: isaac-lido 2e0dd3da0400f71972be071e6d7289fd8bc72959

Verified `bb ci` (59 specs, 17 features, 41 browser examples), and `bb bean-gate verify isaac-k2nf` passed on the squash commit.

feature-baseline: isaac-lido 979e81f23e43c90c0840ea3e82bb67b0e25aff4a
feature-blob: isaac-lido features/messages.feature 97daca626bfb1297ef4c42fd35660e1b4f02eaee
