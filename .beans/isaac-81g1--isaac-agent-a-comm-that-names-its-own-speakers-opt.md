---
# isaac-81g1
title: 'isaac-agent: a comm that names its own speakers opts out of the sender label, and comms can ask who a handle is'
status: completed
type: feature
priority: high
tags:
    - contacts
created_at: 2026-12-11T04:26:47Z
updated_at: 2026-12-11T04:44:37Z
parent: isaac-zt1x
---

Repo: **isaac-agent**. Follow-up to isaac-k841; part of the contacts epic (isaac-zt1x).

## Why

isaac-k841 shows the crew every outside sender's message as `<name>: <text>`. Some comms already write the speaker into the text, and one turn's text may hold several speakers' lines behind a header (a chat room's context block). There the label is wrong: it lands in front of the header and repeats a name the line already carries.

Ruling (Micah, 2026-12-10): such a comm keeps its own lines, opts out of Agent's label, and names each speaker through Agent's lookup, so the installed identifiers (contacts) stay the one source of who is who.

## Change

- **Opt-out.** A turn may be submitted or dispatched with `:names-speakers true`. The turn record keeps it, and the user message that turn writes carries it beside `:from`. The prompt builder does not label a message that has it, in the turn that brings it or on replay. `:from` is stored as before.
- **Lookup for comms.** `isaac.agent.api/identify` takes a handle (`{:kind :handle :comm … :id … :email … :name …}`) and returns what the installed identifiers make of it, or the handle unchanged. It is the same lookup a turn's `:from` gets, with the same rules: an identifier that throws is skipped with a warning, and `:authenticated` survives as the caller gave it.
- **Step.** `a turn is submitted with:` reads the `names-speakers` row as a boolean, as it already does for `authenticated`.
- Handbook: both, in the turn attribution chapter.

## Acceptance

- [ ] The `@wip` scenario at the end of `features/turn/message_sender.feature` passes with the tag removed.
- [ ] Unit specs cover: `api/identify` with the almanac fixture names its known handle and returns an unknown handle unchanged; the fog fixture throwing leaves the handle unchanged; parked, absorbed and continuation messages keep `:names-speakers`.
- [ ] The five isaac-k841 scenarios in the same file pass unchanged.
- [ ] `bb ci` green.

feature-baseline: isaac-agent 4c7f9c7ff09e64276875ba4dd4df1fdbd897bd89
feature-blob: isaac-agent features/turn/message_sender.feature cd5cdefe7f3871cf72e00ec8eb25ec95b23f2a73

## Landed on main (2026-12-11)

Implemented the speaker-label opt-out through direct dispatch, durable submission, parked/absorbed/continuation paths and replay; comm-facing identifier lookup uses the installed module index. The step parses the boolean, and the handbook describes both interfaces.

Verification: `bb ci` — 2368 specs, 0 failures; 1046 feature examples, 0 failures, 1 pre-existing pending. `bb bean-gate verify isaac-81g1 --dir isaac-agent=../isaac-agent-isaac-81g1-land` — PASS on squash commit.

main-sha: isaac-agent 4c82ece158bc7b9fd0174405bdfde1fc4debb240
