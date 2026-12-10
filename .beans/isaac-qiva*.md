
## Planner notes (2026-12-09)

- Scenarios (`@wip`) are on isaac-agent main at `features/session/turn_safety.feature` (`ba08774`): slug marker, re-drive by original handle, lost bulletin, 403 refusal vs plain 403, cancel/claim. Baselined when dispatched, after `isaac-rbwy` lands.
- The step wording is a first cut. Several steps (e.g. "the resumed turn is driven with handle", "the provider was called 1 time", `code` column on `http-error`, the cancel/claim steps) may not exist; the worker writes them. Do not edit scenario text; if a step cannot be expressed, end with `event: conflict` and the gate line.
- `landing-v9.patch` also adds `features/session/bulletin_delivery.feature`, which duplicates the bulletin scenario above. Drop one when landing.
- `landing-v9.patch` applies cleanly (`git apply --check`) on agent main as of `e534a3b` (0.1.105), though main is 7 commits past `0b8130f` and `grover.clj` and `session_steps.clj` changed upstream. Re-run `bb spec` and `bb features`.
