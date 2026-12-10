---
# isaac-96iu
title: 'Cron jobs can require tools: a run without them fails instead of reporting success'
status: scrapped
type: feature
priority: high
created_at: 2026-12-10T16:25:51Z
updated_at: 2026-12-10T17:08:08Z
---

Repo: **isaac-cron** (`src/isaac/cron/service.clj`, `resources/isaac-manifest.edn`, `resources/isaac/cron/handbook.md`).

## What is wrong

On skiff the weekday morning report runs as a cron job. Every Thursday the
host reboots a few hours earlier, and the job's turn was the first to need
the Linear MCP server, so it ran with 24 tools instead of 98 and none of
the `linear__*` ones (isaac-p9e3 fixes the connect; it is a separate
deploy). The turn still produced some assistant text, so `cron.edn`
recorded `:last-status :succeeded` on 2026-12-10, although the report was
never posted. `successful-turn?` only asks whether the turn ended with a
reply. Nothing lets a job say what it cannot work without.

## Fix

A job may carry `:requires`, a list of tool tokens in the same form as a
crew's `tools.allow`: an exact tool (`:fs/read`) or a namespace glob
(`:lens/*`).

When the job fires, before any session is created or turn is run, resolve
the tools the job's crew would be offered on that turn (the same path a
turn uses, including `ensure-policy-tools!`, so a tool provider is asked).
Every token must match at least one offered tool. A tool that is
registered but not allowed for the crew does not count.

If any token is unmatched:

- no session is created and no turn runs;
- `cron.edn` gets `:last-run`, `:last-status :failed` and
  `:last-error "required tools unavailable: <tokens>"`, with the unmatched
  tokens in the order the job lists them, comma separated, without the
  leading colon;
- the log gets `:cron/job-failed` at warn with `:outcome :missing-tools`
  and the same message.

A job without `:requires` behaves exactly as today. The check does not
wait and does not retry: the turn never waits on an MCP server
(isaac-aswr), and servers now connect at boot (isaac-p9e3), so a missing
tool at fire time means the server is really down.

Add `:requires` to the cron job schema in the manifest (a seq of
keywords) and to the frontmatter form (`requires: ["lens/*"]`). Add a
short section to the cron handbook: what `:requires` does, how to set it,
and what a failed run looks like in `cron.edn`.

## Acceptance

- The three scenarios in `features/requires.feature` pass without `@wip`.
- Unit specs cover: several missing tokens are all named in order; a
  namespace glob matched by one tool passes; a job without `:requires`
  resolves no tools up front; the frontmatter form parses.
- `isaac config validate` accepts a job with `:requires` and rejects a
  non-list value.
- The handbook section exists.
- `bb ci` green.

feature-baseline: isaac-cron e700a0f5de1fb334127d2b6cf4101bd69f38df74
feature-blob: isaac-cron features/requires.feature c20e527162cab6016955a056ac732c35cc1033aa

## Landed on main (2026-12-10)

main-sha: isaac-cron 1b1e95619e74dec9c93f986744f0b8591ab17b97

Verified: `bb ci` (37 specs, 33 feature examples) and `bb bean-gate verify isaac-96iu` (PASS). Required tokens are matched against registered, policy-permitted tools before session creation; unavailable tokens fail the scheduled run. Schema, frontmatter, and handbook covered.

## Reasons for Scrapping

Micah's ruling (2026-12-10): a job should not have to demand a tool its crew is already configured with. Isaac should notice by itself when a tool server the crew is allowed is not connected, tell the turn, and have cron record the run as degraded. A new bean will cover that.

The landed work (isaac-cron 1b1e956) and its scenarios (e700a0f) were reverted on isaac-cron main; the tree is back to d13d04e. It was never released or deployed.
