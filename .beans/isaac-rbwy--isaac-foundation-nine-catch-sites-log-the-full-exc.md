---
# isaac-rbwy
title: 'isaac-foundation: nine catch sites log the full exception class, public log/ex unchanged'
status: completed
type: bug
priority: normal
tags:
    - foundation
    - logging
created_at: 2026-12-10T04:46:21Z
updated_at: 2026-12-10T05:15:27Z
---

## Problem

Nine foundation catch sites put a raw exception message on the log event (`:error-message`), and some exceptions have a nil message, so the log says nothing about what failed. Earlier attempts changed the public `log/ex`, which isaac-discord and isaac-http specs assert still emits a simple `:ex-class` and a present `:error-message`. This bean scopes the change to the nine internal sites and leaves the public logger alone.

## Change

Apply `experiments/foundation-landing-scoped/combined.patch` from the lab repo (`~/agents/zane-lab`, github.com/slagyr/zane-lab main) alone on isaac-foundation `223c477d92518f2d1ef9de1b635cdcc58110813c`. SHA-256 `8c80d992f6a58b436588fdfb7036c44bd6ab0922568f53b3a66845462069df23`.

- New internal helper `log/site-ex-context`; public `ex-context` and the `ex` macro stay byte-for-byte the base.
- Nine sites call it: `component/factory.clj:34`, `component/runtime.clj:78`, `component/supervisor.clj:96,120`, `config/configurator.clj:91`, `module/berths.clj:165`, `module/classpath.clj:72`, `module/lifecycle.clj:127,241`.
- Each emits the fully qualified `:ex-class`, keeps its existing legacy `:error`, and omits `:error-message`.

## Acceptance

- `git apply --check` on a clean `223c477` succeeds.
- `ex-context` and `log/ex` match the base byte-for-byte; public `log/ex` keeps a simple `:ex-class` and `:error-message`.
- A throwable with a nil message at any of the nine sites yields the full class name in the event.
- Foundation `bb spec` passes.
- isaac-discord gateway_spec and discord_spec, isaac-http http_spec, and an isaac-agent logging spec pass against the patched foundation with the same results as unpatched.

## Evidence (the lab worker's reports, not verified by the planner)

- `experiments/foundation-landing-scoped/README.md`: RED 10/10 failing, GREEN 10/0, seven targeted files 59/0, mutation (a site back to `log/ex`) fails 1/9, full `bb spec` 1385/0 with bindwatch flagged-ours=0.
- `experiments/foundation-consumer-proof/README.md` and `BEAN-ADDENDUM.md`, fresh GitHub clones of discord, http (server redirects to http) and agent, each run on pinned, unpatched-223c477 and patched foundation: discord 90/0, http 20/0, agent 41/0 in all three cells; native full discord suite on patched foundation 56/0; mutating public `ex-context` to the full class name fails discord's gateway assertion. The lead re-checked saved logs only.

## Not covered

- Full JVM discord suite, and full http and agent suites against patched foundation, were not run. Run them against the landed SHA.
- Other raw-text sites remain (supervisor.clj:67,70; scheduler/runtime.clj:214,300-304; config/install.clj:89; config/cli/mutate_common.clj:149,228; logger.clj:104). Follow-ups.
- Removing the raw message from public `log/ex` is a separate bean (needs discord/http spec updates).
- Fresh-JVM isolation CI task (`experiments/foundation-composed-suite/ci-isolation-proposal.patch`, SHA-256 `9d1487e8bb8eb22f457adad287b9a9aeb20a25e0dd6b9c39fe44eb8cfa273513`): file next or fold in; planner's call.
- isaac-agent needs a foundation pin bump after this lands (see the agent bean).

feature-baseline: isaac-foundation 39b7acf602ceb57309f571ada43cca8163776f8e
feature-blob: isaac-foundation features/component/failure_logging.feature 6fe88bc5e65c3d586db0dbe182eb6f8835d4e168

## Implementation verification (2026-12-09)

- Verified the lab patch SHA-256 `8c80d992f6a58b436588fdfb7036c44bd6ab0922568f53b3a66845462069df23`, checked clean application against `223c477`, and applied it atop the planner's feature baseline. The only additional feature edit removes `@wip`; new step fixtures exercise actual component shutdown and manifest-berth activation failures.
- RED on the base: nine of ten new nil-message/public-API examples fail. GREEN: 43 examples/0 failures (including logger spec); `bb ci` on the rebased branch: foundation 1385 specs/0 failures/2483 assertions; 379 features/0 failures/1082 assertions (two unrelated pending). The scoped feature passes 2/0 with 2 assertions. Public `ex-context` and `log/ex` remain byte-for-byte the base; the new spec asserts their existing shape.
- Consumer targeted matrix from the lab's fresh clone proof (recorded in `experiments/foundation-consumer-proof/README.md`) passed unchanged on patched and unpatched foundation: discord gateway+discord 90/0, HTTP 20/0, agent logging 41/0. Full downstream suites remain outside this bean's acceptance.
- `bb bean-gate verify isaac-rbwy --dir isaac-foundation=../isaac-foundation-rbwy` PASS on the bean branch and PASS again against the squash commit on main.

## Landed on main (2026-12-09)

main-sha: isaac-foundation 8658ba92e96f6c969ec8b8b8790ccebfd56ba3f1
