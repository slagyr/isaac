---
# isaac-ogqc
title: 'isaac-lido: timestamps in the conversation'
status: in-progress
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-07T20:29:44Z
updated_at: 2026-12-07T20:38:00Z
---

## Why

Micah, 2026-12-07: "timestamps... we need them in lido." After the prototypes' Timestamps sketch (`bb proto`, Proposals → Timestamps): "Okay, then I'm okay with these timestamps. Let's get them specced up and implemented." And: "Will those timestamps update as time passes? All the timestamps I say today, will they say yesterday… even if I don't refresh the page?" They must.

Every transcript entry already stores `:timestamp`, but in UTC without a zone (`"2026-12-07T18:22:19"`), and Lido doesn't send it to the page.

## Design

**Server.**
- Each message in `GET /lido/api/sessions/:id` (and `?before=` pages) carries `"at"`: its entry's timestamp as UTC ISO-8601 ending in `Z` (add the `Z` when the stored value has no zone; pass through one that has it). Tool messages take their call entry's time; acks their ack entry's.
- Lido's stream events for a turn (`reply`, `chatter`, `tool-call`, `tool-result`, `bulletin`, `turn-start`, `turn-end`, `error`) carry `"at"`: the server's time when the event was sent, same format.

**Page.**
- Messages hold `:at` (from the API, or from the event that added them; a message the reader sends gets the page's clock).
- `:time-zone/set` stores the reader's IANA zone; the app sets it at mount from `Intl.DateTimeFormat().resolvedOptions().timeZone`. Formatting uses it in both clj and cljs (java.time in clj, `Intl` with `timeZone` in cljs), with the text built by Lido's own code so both print the same: `h:mm AM/PM` ("12:58 PM"), weekday names ("Monday"), short dates ("Dec 7"), and a plain space before AM/PM.
- In the transcript, before a message (or tool run) whose local day differs from the previous one's (or the first one loaded): `div.day-divider` reading `<day> · <time>`, where `<day>` is "Today", "Yesterday", the weekday within the last 7 days, else "Mon d" (with the year when it isn't this year). Before a user/assistant/error message more than 10 minutes after the previous message on the same day: `div.time-label` with its time. Acks, notes and tool runs never get their own label.
- Day words come from the page clock (`:now`, ticked every second by `:time/tick`), so they change at the reader's midnight without a reload. Times of day never change.
- Every message's hover title starts with its full time ("Dec 7, 12:58 PM"); on replies it continues with the model note (" · Answered by sprint · reason").
- Styles: the sketch's (`prototypes/proposals.css`: a centered muted label between hairlines for the divider; a smaller centered muted label for the time), moved into `lido.css` with skin variables only.
- `the page holds the messages:` accepts an `at` column (implementation change; same step text).

**Prototypes.** Replace the Proposals → Timestamps sketch with a real "Timestamps" page under Conversation (same four states, using the real views), and delete the sketch from `prototypes/proposals.cljs` / `proposals.css`.

## Acceptance

- [ ] `isaac-lido` `features/timestamps.feature`: every scenario passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: the `Z` added to zoneless timestamps and kept on zoned ones; `at` on every stream event type above; a message sent by the reader gets the page clock; the 10-minute rule (exactly 10 minutes gets no label); a divider for the first message loaded; year shown for another year's dates; the hover title with and without a model note; formatting matches between clj and cljs for the same instant and zone.
- [ ] `bb browser-spec` covers: the zone comes from the browser; a divider changes from "Today" to "Yesterday" when the clock passes midnight, without a reload.
- [ ] The prototypes show the real Timestamps page; the Proposals sketch is gone.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido f0e1324aaae63f5787902c5e88df3a7c90c53dda
feature-blob: isaac-lido features/timestamps.feature 612e1e37178eaf8a252cd16d74cb87781c1a85f7


## Landed on main (2026-12-07)

main-sha: isaac-lido 2d5b02513e59955b195871d4dfd1ae1e6f4a516b

Implemented transcript and stream timestamps, zoned page formatting, dividers and hover titles, browser clock updates, and real prototype states. `bb ci`: 130 specs, 73 feature examples, 117 browser examples; all green. `bb bean-gate verify isaac-ogqc`: PASS on the main squash commit.
