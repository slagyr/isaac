---
# isaac-drtb
title: 'isaac-agent: the dispatcher acknowledges a turn right away'
status: in-progress
type: feature
priority: normal
tags:
    - dispatch
created_at: 2026-12-06T04:16:07Z
updated_at: 2026-12-06T05:13:35Z
parent: isaac-yet0
blocked_by:
    - isaac-yj4t
---

## Why

Second slice of the dispatch epic (isaac-yet0): the instant acknowledgement. Like the best chat bots, the crew answers almost at once ("On it, checking the beacon logs") so the person knows something is happening while the main model works.

Decisions (2026-12-05, Micah): the ack comes from the dispatcher's answer; it is kept out of the transcript the crew reads; a crew can ack without routing.

## Design

**Config.** `:dispatch` gains `:ack` (boolean) and `:ack-delay-ms` (default 1500). With `:ack true` and no `:candidates`, the dispatcher only writes the ack and the turn runs on the crew's own model.

**The ack.** With `:ack true`, the dispatcher prompt (isaac-agent dispatch, the routing slice) also asks for `"ack"`: one short line in the crew's voice (give the dispatcher the crew's name and the start of its soul). When the answer has an ack and the turn has not produced its reply within `:ack-delay-ms` of the turn starting, send it to the turn's comm as a bulletin `{:kind :dispatch/ack :text …}` (`on-bulletin`) and log `:info :dispatch/ack` with `:session` and `:text`. A reply that arrives first cancels the ack.

**Kept out of the transcript.** The ack is never written to the session transcript and never appears in the main model's messages.

**Memory comm.** Bulletins it records carry their `:kind` and `:text` so the scenario can match them (if they don't already).

**Comms.** How Discord and Lido show the ack is a later slice; this one only sends the bulletin.

**Handbook:** extend the Dispatch section with the ack: config, timing, where it goes, that it is not in the transcript.

## Acceptance

- [ ] `isaac-agent` `features/bridge/dispatch_ack.feature` passes with `@wip` removed. The full suite stays green.
- [ ] Specs cover: the delay (a reply that beats `:ack-delay-ms` sends no ack, checked once here, not as a scenario); ack without routing; an answer with no ack sends nothing.
- [ ] The handbook's Dispatch section covers the ack.
- [ ] `bb ci` green on isaac-agent.

feature-baseline: isaac-agent f8fbabd3a4362e67bae4398b754f19d7a4bc65c7
feature-blob: isaac-agent features/bridge/dispatch_ack.feature 02215700e7ff6c474ba5fdfaea1b42a305115e65

## Landed on main (2026-12-06)

main-sha: isaac-agent fa1e9095d122c3f0169a83ada36d39ffa0c93cf5

Implemented dispatch ack-only and routed responses, reply cancellation, transcript isolation and handbook documentation. `bb ci` passed (2146 specs, 993 features; 1 pre-existing pending); `bb bean-gate verify isaac-drtb --dir isaac-agent=../isaac-agent-isaac-drtb` passed on the squash commit.
