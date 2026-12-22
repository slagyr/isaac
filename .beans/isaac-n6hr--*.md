
## Planner note (2026-12-22)

Baselined on isaac-cli-proxy 8c96d4e: `features/reconnect.feature` (14) and `features/grace_retry.feature` (8, includes the 4 polish scenarios), all `@wip`. NOT frozen, ride with the worker from proxy-polish.diff because they edit existing running scenarios: `features/remote.feature` ("keeps reconnecting through a 30 s outage": attempt 1 + "reconnected after 7 attempts") and the `features/integration.feature` host change to 127.0.0.1, plus the handbook. Dispatch only after isaac-xi49 has landed.
