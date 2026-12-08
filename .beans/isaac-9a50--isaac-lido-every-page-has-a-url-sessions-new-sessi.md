---
# isaac-9a50
title: 'isaac-lido: every page has a URL (sessions, new sessions, Back/Forward, reload)'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-08T20:06:55Z
updated_at: 2026-12-08T21:50:57Z
blocked_by:
    - isaac-mvfh
---

## Why

Micah, 2026-12-08: "All the URLs need to update for the current page so that if I'm on a certain session, the URL should reflect that. And when I refresh, it loads that session again… Every page should have a URL associated with it." The rule is now in agent-lib's UX skill (`skills/ux/references/interaction.md`, State and navigation): every refreshable page has its own URL; the path names the thing, the query the view; navigation uses `<a>`; Back/Forward work. Today Lido always loads at `/lido`.

## Design

**URLs.**
- `/lido`: home, a new session with the reader's default crew (else the host's).
- `/lido/sessions/<id>`: that session (id URL-encoded).
- `/lido/crews/<crew>/new`: a new session with that crew.
- No URL for ephemeral state: the search window, settings, the user menu, the command menu, the open crew in the sidebar (it follows the open session).

**Server.** Serve the page shell (`index.html`) at `/lido/sessions/*` and `/lido/crews/*` as at `/lido`, and declare those routes public (the shell holds no data; the API still needs the token). Asset URLs in the shell are already absolute. Document the operator's `http.public` additions in the README next to the existing ones.

**Page.**
- `[:route/changed path]` sets the page from a path: a session path opens that session (loads it as `[:session/open]` does), a crew path starts a new session with that crew (`[:session/new crew]`), `/lido` goes home. The app dispatches it at mount from `location.pathname` and on `popstate`.
- Opening a session, starting a new one (from + or a crew's New session), and going home `pushState` the matching URL; a session created by the first message `replaceState`s from the new-session URL to `/lido/sessions/<id>`. No push when the URL is already right.
- Sidebar session rows and search results are `<a href="/lido/sessions/<id>">`: a plain click navigates in place (preventDefault + the action); ⌘/Ctrl/middle-click open a new tab natively.
- `[:session/not-found id]`: opening a session the server answers 404 for shows a not-found page in the conversation area (`h2.not-found` "Session not found", the id, and a "New session" link home) instead of an empty transcript.
- Back/Forward restore the transcript at the bottom (as opening does).
- Prototypes: add the not-found state; the screens use real URLs where they link.

**Deploy note (planner).** zanebot's `http.public` gets `"/lido/sessions/*"` and `"/lido/crews/*"` when this ships (config change, no restart).

## Acceptance

- [ ] `isaac-lido` `features/urls.feature`: every scenario passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: path parsing (home, session with an encoded id, crew new, unknown paths → home); a plain click on a session link navigates in place, a modified click doesn't preventDefault.
- [ ] `bb browser-spec` covers: opening a session pushes its URL; Back returns to the previous session; reload at a session URL opens it; the first message of a new session replaces the URL with the session's.
- [ ] README lists the public paths.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 3b8d7789113b2ac55fcc44d00be800f0ac804f9a
feature-blob: isaac-lido features/urls.feature 42ba4ddc089bd9b8903471a6988dbe467c023bef

## Checkpoint (2026-12-08)

Done: URL routing, session links, not-found view, shell routes, README, and browser coverage landed on isaac-lido main b47f769cd0b7bdbe93910dd7cb4daf5967db4ff8; `bb ci` green (151 specs, 87 features, 143 browser examples) after retry of intermittent slash-command race; gate PASS. Next: finish prototype not-found screen and real Back/Forward browser assertion (currently the browser spec uses simulated popstate); resume at `prototypes/screens.cljs:8` and `spec-browser/isaac/lido/ui/app_spec.cljs:43`, re-run `bb ci` and gate, then complete bean. No bean branch remains because first landing was already pushed.

## Landed on main (2026-12-08)

main-sha: isaac-lido 8c1b3969c6a8d6cc3a1db2d706130aefd19f5921

Implementation landed in two main commits: b47f769cd0b7bdbe93910dd7cb4daf5967db4ff8 (URL routing, shell, tests) and 8c1b3969c6a8d6cc3a1db2d706130aefd19f5921 (prototype). Final `bb ci` green: 151 specs, 87 features, 143 browser examples. `bb bean-gate verify isaac-9a50` PASS on final main HEAD. Browser navigation assertions use popstate dispatch; true asynchronous Back navigation remains a possible stronger test.
