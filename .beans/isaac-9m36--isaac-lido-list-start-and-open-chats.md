---
# isaac-9m36
title: 'isaac-lido: list, start and open chats'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-05T21:36:26Z
updated_at: 2026-12-05T22:20:31Z
blocked_by:
    - isaac-9kjh
---

## Why

Lido's second slice: the read side of chatting. The page lists your chats, starts a titled chat with a chosen crew, and opens a chat's conversation. Sending messages and live replies are the next slice (the Lido comm).

Decisions (2026-12-05, Micah): a Lido chat is an Isaac session tagged `:lido`; Lido keeps titles in its own record (sessions have no title field); you pick the crew per chat.

## Design

**Server (`src/isaac/lido/`), all routes `:scope :lido`, never `:public`:**
- `POST /lido/api/chats` takes JSON `{"title", "crew"}`. An unknown crew (not under config `:crew`) answers 400 `{"error": "unknown crew: <name>"}`. Otherwise open a session through isaac-agent (`isaac.agent.api/create-session!` or the `SessionStore` `open-session!`) with `:crew`, `:tags #{:lido}` and `:origin {:kind :lido}`, under a minted id starting `lido-`. Record the title and answer 201 with the chat `{"id", "title", "crew", "updated"}`.
- `GET /lido/api/chats` answers `{"chats": [...]}`: only sessions tagged `:lido`, newest `updated` first. A Lido-tagged session with no recorded title uses its id as the title.
- `GET /lido/api/chats/:id` answers the chat plus `"messages": [{"role", "text"}]` from the session's full record (the chronicle, so compaction doesn't hide earlier messages), user and assistant messages only, text through isaac-agent's transcript helpers. A session that isn't tagged `:lido`, or doesn't exist, answers 404.
- `GET /lido/api/crews` answers `{"crews": [sorted crew ids], "default": <defaults.frequencies.crew or null>}`.
- Titles live in Lido's own record under the Isaac state directory (e.g. `lido/chats.edn`, `{session-id {:title …}}`), written atomically. Module state stays out of the session record.
- New feature step in `feature-steps/isaac/lido/`: `the response JSON contains:`, a `path | expected` table over the last HTTP response's JSON body. Paths are dot-separated with numeric indexes (`chats.0.title`); expected values are JSON literals. Model it on foundation's `the stdout JSON contains:`.

**Page (`src/isaac/lido/ui/`):**
- After sign-in the page loads `/lido/api/chats` and `/lido/api/crews`.
- The chat list shows titles; choosing one loads and shows its conversation, user and assistant messages styled apart.
- "New chat" opens a small form: title, and a crew select with the default preselected. Creating it posts, adds it to the top of the list and opens it.
- The composer stays disabled with a note that sending comes next.
- Pure state changes stay in `actions.cljc`, rendering in `views.cljc`; fetches go through the token-carrying helper from isaac-9kjh.

**Handbook:** a "Chats" section: what a chat is (a `:lido`-tagged session, title in Lido's record), the four API routes, how to verify (`/lido/api/chats`), and troubleshooting (a chat missing from the list: its session isn't tagged `:lido`; "unknown crew").

## Acceptance

- [ ] `isaac-lido` `features/chats.feature`: all six scenarios pass with `@wip` removed. The other features stay green.
- [ ] `bb spec` covers the new actions, views and the server's chat functions.
- [ ] `bb browser-spec` covers: the chat list renders from the API, choosing a chat shows its conversation, and New chat posts and opens the new chat.
- [ ] `bb ci` green on isaac-lido.
- [ ] The handbook chapter has the Chats section.

feature-baseline: isaac-lido 66db23dbea247805aa87c5bfe39884f498b0ca0c
feature-blob: isaac-lido features/chats.feature 846e3af3df3fffb91f7caf91379407de6b23069f


## Work checkpoint (2026-12-05)

Done: server chats/routes, feature step, actions/views, handbook; bb spec (51/0) and bb features (13/0) green before browser harness refactor. Next: browser harness event sequencing in spec-browser/isaac/lido/browser_harness.cljs:78; bb browser-spec currently red (run never finishes after replacing fixed timers with requestAnimationFrame, likely virtual-time-budget suppresses animation frames). Restore deterministic callbacks or use task queues; then bb ci and bean gate. Resolved by using DOM event callbacks with a short harness render tick; bb ci and gate passed, landed on main as recorded below.


## Landed on main (2026-12-05)

main-sha: isaac-lido 4103c42ef75ce7b59d10a2e2c33336c2e2836061

Verification: bb ci green (51 specs, 13 features, 37 browser specs); bb bean-gate verify PASS on main.
