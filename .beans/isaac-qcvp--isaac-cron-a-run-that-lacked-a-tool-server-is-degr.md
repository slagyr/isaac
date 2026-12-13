---
# isaac-qcvp
title: 'isaac-cron: a run that lacked a tool server is degraded and raises attention'
status: in-progress
type: feature
priority: normal
tags:
    - cron
created_at: 2026-12-13T17:58:48Z
updated_at: 2026-12-13T18:41:40Z
parent: isaac-s264
blocked_by:
    - isaac-mkc3
---

Repo: **isaac-cron**. Third of three beans split from isaac-s264. Needs isaac-mkc3 (isaac-agent) landed first.

## Why

A scheduled job whose prompt depends on a tool server's tools runs when that server is down, writes its report without them, and records `succeeded`. On the skiff a morning report ran for days that way. Since isaac-mkc3 the finished turn carries `:unavailable-tool-servers`.

Decided by Micah, 2026-12-13: such a run is `degraded`, a third status beside `succeeded` and `failed`, and it also raises attention.

## Change

- Move the isaac-agent pin (and the agent-spec pins beside it) to the sha where isaac-mkc3 landed on main, or later.
- **Degraded.** In `fire-job!`, a turn that succeeded (it replied) and whose result carries `:unavailable-tool-servers` records `:last-status :degraded` and `:last-error "tool server unavailable: <names, comma separated, in name order>"`. A turn that failed is still `failed`, whatever servers were down. A `:cron/job-degraded` warn log line names the job and the servers.
- **Attention.** A degraded run posts attention through the public function isaac-mkc3 adds to `isaac.agent.attention`, with content that names the job and the servers, throttled per job (one notice per job per hour). Delivery of the job's own reply is unchanged: the report still goes out.
- **A clean run clears it** the way it clears a failure today (the existing isaac-7ngj scenario covers the path; `last-error` goes back to nil).
- **A finite job** that is removed after a degraded run archives `degraded` as its last status, as it archives any status.
- **`cron list` shows it.** A fourth column, LAST, holds each job's last status from `cron.edn` (`succeeded`, `failed`, `degraded`, `expired`), or `-` for a job that has not run. Columns stay padded to the longest value, two spaces apart. The usage summary says "List jobs, next run and last status".

## Acceptance

- [ ] "a cron run without a tool server it may use records degraded and raises attention" in `features/scheduling.feature` passes with `@wip` removed, against the moved agent pin.
- [ ] "cron list shows how each job's last run went" in `features/rules.feature` passes with `@wip` removed. The two existing `cron list` scenarios are updated only as far as the new column requires (their rows gain the LAST header and `-`).
- [ ] Specs: a failed turn with servers down stays `failed`; the attention notice is throttled per job.
- [ ] Existing features pass against the moved pin. `bb ci` green.

feature-baseline: isaac-cron 8cc4a8648e10f70edb7d4f16dd4b0ead9fcba039
feature-blob: isaac-cron features/scheduling.feature ae42318e2ab3ec4065a4f38732f8495ebfc57423 159
feature-blob: isaac-cron features/rules.feature 785190787793b398bd73fe68e22b457d5594d558 163

## Planner note (2026-12-13)

isaac-mkc3 landed on isaac-agent main at `4f448ff41d31a52ac1df6f79b40da8a04ccace59`: move the agent pins to that sha or later. What it added, by name: the `:unavailable` key on an `:isaac.agent/tool-providers` entry (a symbol; the function is called with no arguments, or with the module index if it does not take zero), `isaac.agent.tool.registry/unavailable-namespaces`, the turn result key `:unavailable-tool-servers`, the public `isaac.agent.attention/maybe-notify!` (cfg, throttle-key, content), and the step `Given the tool server {name:string} is unavailable` in the shared session steps.


## Landed on main (2026-12-13)

main-sha: isaac-cron e3b0955517f70ac3de7f636bfdf649e74bf51a5a

Acceptance: bb ci green (33 specs, 32 features); bb bean-gate verify PASS on landed main. Failed turns remain failed with unavailable servers; per-job attention throttle covered by spec.
