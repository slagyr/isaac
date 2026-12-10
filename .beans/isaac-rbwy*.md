
## Worker notes (planner, 2026-12-09)

- Scenarios are in `features/component/failure_logging.feature` (`@wip`, baselined above). They need two new fixtures/steps the worker writes: "the widget component throws a message-less IllegalStateException when it stops" and "a module whose activation throws a message-less IllegalStateException". Remove `@wip` when green. Do not edit the scenario text; the gate checks it.
- `combined.patch` is more than the nine sites: it also carries `bb.edn` / `test_timeout.clj` changes (300s test timeout, `jvm-features`, `features-slow` tasks), `log_steps_spec`, and three config specs (F1-F6). Review before landing; if the timeout work is unwanted, drop it and say so in the landing note.
- `223c477` is on foundation main today; if main moved, rebase and re-run `bb ci`.
