---
# isaac-hl3e
title: 'isaac-lido: sessions, not chats — every session, titles on the session'
status: in-progress
type: task
priority: normal
tags:
    - lido
created_at: 2026-12-05T23:32:41Z
updated_at: 2026-12-06T00:04:08Z
blocked_by:
    - isaac-hvik
---

## Why

isaac-9m36 introduced "chats": Isaac sessions tagged `:lido`, with titles in Lido's own record (`lido/chats.edn`). Micah, 2026-12-05: use Isaac's word, sessions; keep the title on the session (isaac-hvik adds `:title`); and Lido opens every session, not only the ones it started.

## Design

**Server:**
- Routes become `GET`/`POST /lido/api/sessions` and `GET /lido/api/sessions/:id`, all `:scope :lido`. The `/lido/api/chats*` routes go away (nothing is deployed yet, so no compatibility path).
- JSON key `sessions` instead of `chats`. A session is `{"id", "title", "crew", "updated"}`; `title` is the session's `:title`, or null when untitled.
- The list holds every session on the host, newest `updated` first. No tag filter.
- `GET /lido/api/sessions/:id` opens any existing session; a missing one answers 404.
- `POST` opens a session with `:crew`, `:title` and `:origin {:kind :lido}` under a minted `lido-` id. No `:lido` tag.
- Delete Lido's title record (`lido/chats.edn` and the code that reads and writes it). Rename `isaac.lido.chats` to `isaac.lido.sessions` and the feature steps file to match.
- Repin isaac-agent in `deps.edn` to the isaac-agent main commit that landed isaac-hvik, keeping foundation and http pins coherent.

**Page:** state, actions, views and specs say session instead of chat. The list shows the title, or the id when untitled, plus the crew. The button can still read "New chat" (user-facing wording).

**Handbook:** the Chats section becomes Sessions: every session on the host, titles shared with `isaac sessions set <id>.title`, and the `:lido` scope's reach (a Lido token can read every session's conversation, so mint it only for people who may).

## Acceptance

- [ ] `isaac-lido` `features/sessions.feature`: all six scenarios pass with `@wip` removed. The other features stay green.
- [ ] One-time check: `git grep -n -i -E 'chats|:lido\}|#\{:lido' -- src spec spec-browser resources feature-steps` in isaac-lido prints nothing about chats or the `:lido` tag (the `:lido` scope stays).
- [ ] `bb spec` and `bb browser-spec` updated for sessions.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 96c71d6976a75cad7779c5d22f2a86317b8d40c5
feature-blob: isaac-lido features/sessions.feature 45ee07a92838f4449bf286eeb5f4621f1e340378

## Implementation notes

Lido now lists and opens all Isaac sessions; session titles are stored by isaac-agent, with no Lido title record or tag. Routes, page, browser harness, and handbook use sessions. Pinned isaac-agent to isaac-hvik main commit `43e5f95590d37557deffaca32393a0d323b88298`. `bb ci`: 52 specs, 13 feature examples (including all six sessions), 37 browser examples; all green. One-time grep found only the expected route `:scope :lido` entries and the handbook's origin `{:kind :lido}`.

## Landed on main (2026-12-05)

main-sha: isaac-lido 774431c80c9083f9a3adae00827d2bda1cd5d267
