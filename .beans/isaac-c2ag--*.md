
## Planner note (2026-12-22)

Baselined on isaac-discord 3796a3f: the Acceptance gherkin is committed `@wip` as `features/comm/discord/gateway_resume.feature` (6 scenarios; the last, which used `Or`, is split into two). fix.v2.patch's one-line edit to `features/comm/discord/reconnect.feature` (`:warn` → `:info` reconnect-requested) does not apply to main (27ef4c7) and edits a running scenario, so it is NOT frozen: the worker re-applies it by hand with the src change. Re-run reconnect.feature before landing.

## Implementation checkpoint

- The approved v2 production changes, JVM regression specs, and `reconnect.feature` log-level update are already on `isaac-discord` main via `isaac-9tj3` (`3ae37ba`, released in `27ef4c7`). Do not reapply the older lab patch over them.
- At the planner baseline (`3796a3f`), `ISAAC_GIT=1 bb ci` passed (56 native specs, 136 JVM specs, 70 features). Remaining: wire and enable the six baselined `gateway_resume.feature` scenarios against the existing implementation, re-run CI, and verify the bean gate.
