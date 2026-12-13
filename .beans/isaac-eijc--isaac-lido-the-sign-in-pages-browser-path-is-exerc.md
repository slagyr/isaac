---
# isaac-eijc
title: 'isaac-lido: the sign-in page''s browser path is exercised by a scenario'
status: completed
type: task
priority: normal
created_at: 2026-12-12T06:16:09Z
updated_at: 2026-12-13T04:12:17Z
---

Repo: **isaac-lido**.

## Why

On 2026-12-11 the sign-in page showed only its heading on a live host. `app.cljs` handed the fetched sign-in methods, and the Google credential, to `dispatch!` as an action argument, while the `:sign-in/methods` and `:sign-in/credential` actions read only the event value. Both stored nothing. Fixed on main (the actions now take the argument first); the scenarios never caught it because page scenarios hand the view ready-made state and nothing runs the path from the fetched `/lido/sign-in` body to the rendered page.

## Wanted

A scenario that starts from the body `GET /lido/sign-in` returns and ends at what the page shows, going through the same action the browser code dispatches, and likewise from a received credential to a signed-in page. Likely shape: the browser glue's two calls move into a function in the shared .cljc that both app.cljs and a page step can call.

Draft: the steps need designing (a new step is likely, which needs Micah's approval) before scenarios are written and baselined.

## Resolved (planner, 2026-12-12)

No new step was needed. The page's browser specs (`bb browser-spec`, the real `app.cljs` in headless Chrome) now cover the whole path:

- **Fetched list to page state**: new spec "holds the sign-in methods the server lists, as fetched by the page itself". The harness lets the page fetch `/lido/sign-in` from the test server and records what reached the store. It fails if the fetched methods do not arrive, which is the fault of 2026-12-11. On main as isaac-lido 56ac99f.
- **Page state to what is shown**: existing spec "renders only Google when token sign-in is not allowed".
- **Received credential to signed in**: spec "a reloaded Google sign-in initializes renewal and stores its new credential" (isaac-ife8).

221 browser specs green.

main-sha: isaac-lido 56ac99f
