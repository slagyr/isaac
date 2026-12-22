
## Planner note (2026-12-22)

Baselined on isaac-cli-server 12516c9: the 11 new `@wip` scenarios in `features/cli/endpoint.feature` (10 stack + the polish attach-ack grace-ms scenario). Steps, src, specs, PROTOCOL.md, handbook and manifest come from server-stack.diff then server-polish.diff (feature hunks already applied; skip them). Remove `@wip` as each binds. Bump the cli-server pin in isaac modules.edn after landing; isaac-n6hr ships after this.
