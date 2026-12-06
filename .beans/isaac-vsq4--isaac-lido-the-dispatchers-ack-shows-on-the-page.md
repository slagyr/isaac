---
# isaac-vsq4
title: 'isaac-lido: the dispatcher''s ack shows on the page'
status: completed
type: feature
priority: high
tags:
    - lido
    - dispatch
created_at: 2026-12-06T22:36:40Z
updated_at: 2026-12-06T22:40:29Z
parent: isaac-yet0
---

## Why

Dispatch (isaac-yet0) can acknowledge a turn right away: the dispatcher's one-line ack in the crew's voice reaches the comm as a `dispatch/ack` bulletin while the main model works. Lido ignores bulletins (no `on-bulletin`, so the protocol's no-op runs), so the page shows nothing until the first tool call or reply. Micah, 2026-12-06: "It's not responding with an ack. It's just jumping to tool calls and making me wait for a response." The ack is already produced on the host (e.g. "Switching to Opus for the deep build."); Lido drops it.

## Design

**Server.**
- Bump isaac-lido's isaac-agent dependency (and isaac-agent-spec) to a version with dispatch (0.1.101, c097082 or later), so the feature's dispatcher runs.
- The Lido comm implements `on-bulletin`: every bulletin goes out on the event stream as `{"type": "bulletin", "session", "kind", "text"}`, `kind` being the bulletin's kind without the leading colon (`dispatch/ack`, `compaction/start`, …). A bulletin with no text is still sent with its kind.
- Bulletins are not stored, and reopening a session does not show them.

**Page.**
- A `dispatch/ack` bulletin shows in the conversation as the crew speaking: the crew's avatar and color, the text in italics, smaller than a reply. It replaces the rotating playful line under the thinking indicator for that turn; the wave keeps running until the reply streams in. The ack line stays in the conversation for the rest of the page's life.
- Compaction bulletins show as a soft one-line note in the muted color ("Tidying up my notes…" for `compaction/start`, nothing extra for success; a failure shows its text).
- Other kinds are ignored by the page.
- Respect `prefers-reduced-motion` as elsewhere.

**Handbook:** the page section mentions the ack line.

## Acceptance

- [ ] `isaac-lido` `features/messages.feature`: "the dispatcher's ack reaches the page before the reply" passes with `@wip` removed. The other features stay green.
- [ ] Specs cover the bulletin event shape, including the kind's name without a colon and a bulletin with no text.
- [ ] `bb browser-spec` covers: an ack bulletin renders as the crew's italic line in the crew's color and replaces the playful line; a compaction start shows the soft note.
- [ ] The handbook's page section mentions the ack.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido f432e416aaf43156d31bfb3bd4506642cc1de255
feature-blob: isaac-lido features/messages.feature 4e17824759e1beab2afe91f647e881896c9b5d1d

## Landed on main (2026-12-06)

main-sha: isaac-lido b56ae6069982193b4520729e05d7df415e2f7e57

## Implementation notes

Lido streams text and textless bulletins with plain kinds; only dispatch/ack and compaction start/failure appear on the page. Acknowledgements stay in page state but not the chronicle. Pinned isaac-agent and isaac-agent-spec to c097082. `bb ci` and `bb bean-gate verify isaac-vsq4` passed on the landed commit.
