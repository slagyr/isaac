---
# isaac-gp10
title: 'isaac-lido: Lido''s own session list, search, untitled sessions'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-06T04:07:11Z
updated_at: 2026-12-06T04:17:19Z
---

## Why

First feedback from using Lido on a real host (about 1,300 sessions): the list showed every session in history, which is far too many; starting a session asked for a title; and there was no way to find a session.

Decisions (2026-12-05, Micah): a new session needs no title; Lido's list holds only Lido's own sessions (started in Lido, or opened in Lido); every other session is reached by search; a session opened from search stays in Lido's list. This replaces the earlier "Lido lists every session" decision. Lido can still open and talk in any session.

## Design

**Creating:** `POST /lido/api/sessions` takes an optional `"title"` and an optional `"crew"`. With no crew, use the host's default crew (`defaults.frequencies.crew`); with neither a crew nor a default, answer 400 `{"error": "a new session needs a crew"}`. An unknown crew is still 400 `unknown crew: <name>`. A session with no title has no `:title` (don't store a placeholder).

**Labels:** every session in a list carries `"label"`: its title; else the text of its first user message (first line, trimmed, cut to 80 characters with "…"); else `"New session"`. The page shows the label; `"title"` stays the real title or absent.

**Lido's list:** `GET /lido/api/sessions` with no `q` returns Lido's sessions: those with origin kind `:lido`, plus those opened in Lido, newest first by `:updated-at`. Lido remembers opened sessions in its own record under the Isaac root (e.g. `lido/opened.edn`, a set of session ids, written through the nexus fs); ids of sessions that no longer exist are skipped.

**Opening:** `GET /lido/api/sessions/:id` adds the id to Lido's opened record (once). Sending a message into a session (`POST …/messages`) does the same.

**Search:** `GET /lido/api/sessions?q=<text>` searches every session on the host: a case-insensitive substring match on id, title and crew. Newest first, at most 50 results, each with the same fields as the list (including `label`). A blank `q` is the same as no `q`. Transcript text is not searched.

**isaac-http test step fix:** the in-process ("direct") path of `send-http` in `spec/isaac/http/server_steps.clj` puts the whole path, query string included, in `:uri`, so no route matches a path with `?…` (404). Split it into `:uri` and `:query-string`. Push that to isaac-http main and repin isaac-lido on it.

**Page:**
- "New chat" asks for no title: a crew picker (preselected with the default) and a start button; starting opens the new session with the composer focused.
- A search box above the list. Typing searches (debounced ~250 ms) and shows results in place of the list; clearing it shows Lido's list again. Opening a result opens the session, and it then appears in Lido's list.
- List rows show the label, the crew and a relative time.

**Handbook:** update the Sessions section: what Lido's list holds, how to find other sessions, labels.

## Acceptance

- [ ] `isaac-lido` `features/sessions.feature`: all scenarios pass with `@wip` removed. The other features stay green.
- [ ] The isaac-http direct-path step passes query strings; isaac-http's suite stays green; isaac-lido pins the new isaac-http sha.
- [ ] Specs cover: label rules (title, first message, cut at 80 with "…", "New session"); the opened record (added once, missing sessions skipped); search matching (case, id, title, crew; the 50 cap).
- [ ] `bb browser-spec` covers: New chat without a title; typing in search shows results and clearing restores the list; opening a result adds it to the list.
- [ ] Lido's list with no `q` leaves out sessions from other comms that were never opened in Lido (checked once here, not as a scenario).
- [ ] `bb ci` green on isaac-lido.
- [ ] The handbook's Sessions section is updated.

feature-baseline: isaac-lido b6dcc1c4d3c2dce319a21f38462b2af57548397f
feature-blob: isaac-lido features/sessions.feature 2828207f9a1e1cfaa2d09821462c3b69c065256d

## Landed on main (2026-12-05)

main-sha: isaac-http 709d2f7d847ce95b0355dc48b54d1e6714ca1574
main-sha: isaac-lido 9c8a57a023fafec61c484018f951c444c0ac83c9

Verified: isaac-http bb ci (126 examples); isaac-lido bb ci (63 specs, 21 features, 44 browser specs); bb bean-gate verify isaac-gp10 PASS on squash commit.
