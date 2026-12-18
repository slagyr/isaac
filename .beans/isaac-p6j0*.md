
## Scenarios / new steps (planner, 2026-12-18)
`features/llm/provider_wall_login.feature` in isaac-agent (3 `@wip`: login clears wall; unchanged tokens keep it; other provider's login keeps it). New steps needed: `the provider {string} is walled`, `the provider {string} is not walled`, `the stored oauth tokens for {string} are replaced by a fresh login`, `the stored oauth tokens for {string} are rewritten unchanged`. Fix direction in Trace above; confirm against deployed 5eb243f (not in public repo — the trace read 46134ff).
