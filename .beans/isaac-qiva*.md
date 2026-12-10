
## Planner notes (2026-12-09)

- Scenarios (`@wip`) are on isaac-agent main at `features/session/turn_safety.feature` (`ba08774`): slug marker, re-drive by original handle, lost bulletin, 403 refusal vs plain 403, cancel/claim. Baselined when dispatched, after `isaac-rbwy` lands.
- The step wording is a first cut. Several steps (e.g. "the resumed turn is driven with handle", "the provider was called 1 time", `code` column on `http-error`, the cancel/claim steps) may not exist; the worker writes them. Do not edit scenario text; if a step cannot be expressed, end with `event: conflict` and the gate line.
- `landing-v9.patch` also adds `features/session/bulletin_delivery.feature`, which duplicates the bulletin scenario above. Drop one when landing.
- `landing-v9.patch` applies cleanly (`git apply --check`) on agent main as of `e534a3b` (0.1.105), though main is 7 commits past `0b8130f` and `grover.clj` and `session_steps.clj` changed upstream. Re-run `bb spec` and `bb features`.

## Dispatch notes (planner, 2026-12-09)

- Foundation landed: `isaac-rbwy` main-sha isaac-foundation `8658ba92e96f6c969ec8b8b8790ccebfd56ba3f1`. Bump the agent's isaac-foundation pin to this SHA.
- Agent main moved to `4745943` (isaac-ilfg: cancel running turns across crews and subagents). `landing-v9.patch` no longer applies cleanly: `spec/isaac/agent/tool/registry_spec.clj:237` and `src/isaac/agent/session/store/spi.clj:61` conflict. Port those hunks by hand onto main; ilfg also touches cancel, so check the cancel/claim scenario against its new behavior.

## Rebaseline (planner, 2026-12-10)

Answering the hold. Contract corrected on agent main `d76d0cb`, rebaselined above (newest lines in force):
- Lost-bulletin scenario now sets up its own 200-token `local` model and points crew `main` at it, so compaction actually triggers.
- 403 scenarios assert product log events, no new logging: policy refusal → `:error :chat/error` with `status 403`, `error-code content_filter`, and no `:chat/provider-auth-rejected`; plain 403 → `:warn :chat/provider-auth-rejected` with `status 403`.
- The three undefined steps (`:33` resume handle, `:76` provider call count, `:95` cancel/claim) are yours to implement as written. Status went in-progress → draft → todo only so baseline could run; resume on `bean/isaac-qiva` (1a00d66).

## Planner resolution: landing conflict (2026-12-10)

Answering the landing conflict. No contract change; no rebaseline needed.
- agent main is now `3910560` (isaac-csq1 added `get-cancellation-marker`). Re-squash `bean/isaac-qiva` onto it.
- Conflict in `src/isaac/agent/session/store/memory.clj` (~:526): keep BOTH `get-turn-marker` and `get-cancellation-marker`, and normalize BOTH with `(c/session-id session-id)`. A cancel on a named session (e.g. "Quiet Llama") must look under the slug, or it misses the marker, which is the bug this bean fixes.
- Check the sidecar path too: `impl_common.clj:553` `get-cancellation-marker*` must find a named session by slug. Add a spec if it does not.
- Then re-run `bb ci`, `bb bean-gate verify isaac-qiva`, and land. If main moves again, re-squash; do not stall for that alone.
