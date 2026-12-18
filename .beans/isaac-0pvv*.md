
## Trace (2026-12-18 18:58Z, isaac-episodes main 0e3c2f5 — matches modules.edn pin)
- `lifecycle.clj` `gist-provider+model` (l.126) resolves `:episodes :gist-model` once and returns a single provider/model. No `provider-wall/active-wall` check, no fallback list.
- Close path: `maybe-close-if-cold!` (l.~577) calls `close-episode!`; on failure it logs `:episodes/close-failed` at warn and leaves the episode `:open`, so the next TTL sweep retries it. That is the per-sweep repeat (~150 per 2000 log lines while chatgpt was walled). Close failures are NOT throttled.
- Seal path (`worker.clj` `report-seal-result!`) already throttles `:episodes/seal-failed` to power-of-two consecutive failures. Close should do the same.
- Recovery is already implicit: failed episodes stay open and re-close once the provider answers. The "re-seal after recovery" acceptance line can be dropped.

## Revised acceptance (draft)
1. `gist-model` accepts a vector (fallback chain), tried in order; a provider with an active wall is skipped without a request.
2. Close failures log once per consecutive-failure power of two per episode (as seal does), not per sweep.
3. Single keyword `gist-model` still works unchanged.
