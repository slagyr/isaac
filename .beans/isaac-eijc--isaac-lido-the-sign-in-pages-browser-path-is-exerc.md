---
# isaac-eijc
title: 'isaac-lido: the sign-in page''s browser path is exercised by a scenario'
status: draft
type: task
created_at: 2026-12-12T06:16:09Z
updated_at: 2026-12-12T06:16:09Z
---

Repo: **isaac-lido**.

## Why

On 2026-12-11 the sign-in page showed only its heading on a live host. `app.cljs` handed the fetched sign-in methods, and the Google credential, to `dispatch!` as an action argument, while the `:sign-in/methods` and `:sign-in/credential` actions read only the event value. Both stored nothing. Fixed on main (the actions now take the argument first); the scenarios never caught it because page scenarios hand the view ready-made state and nothing runs the path from the fetched `/lido/sign-in` body to the rendered page.

## Wanted

A scenario that starts from the body `GET /lido/sign-in` returns and ends at what the page shows, going through the same action the browser code dispatches, and likewise from a received credential to a signed-in page. Likely shape: the browser glue's two calls move into a function in the shared .cljc that both app.cljs and a page step can call.

Draft: the steps need designing (a new step is likely, which needs Micah's approval) before scenarios are written and baselined.
