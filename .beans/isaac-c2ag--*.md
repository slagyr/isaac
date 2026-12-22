
## Planner note (2026-12-22)

Baselined on isaac-discord 3796a3f: the Acceptance gherkin is committed `@wip` as `features/comm/discord/gateway_resume.feature` (6 scenarios; the last, which used `Or`, is split into two). fix.v2.patch's one-line edit to `features/comm/discord/reconnect.feature` (`:warn` → `:info` reconnect-requested) does not apply to main (27ef4c7) and edits a running scenario, so it is NOT frozen: the worker re-applies it by hand with the src change. Re-run reconnect.feature before landing.
