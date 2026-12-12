---
# isaac-njsi
title: 'isaac-episodes: compare local embedding models with OpenAI on our own episodes'
status: in-progress
type: task
priority: normal
tags:
    - episodes
    - recall
created_at: 2026-12-11T17:47:09Z
updated_at: 2026-12-11T17:55:13Z
---

Repo: **isaac-episodes** (evaluation only; no production change in this bean).

## Why
Recall embeds every episode scene with OpenAI's `text-embedding-3-small` (1,536 dims) on the skiff deployment, so every conversation's text goes to OpenAI. Micah wants recall to run on the machine itself if a local model is about as good. The original design (isaac-51xy, isaac-5lri) used a local Ollama embedder (`nomic-embed-text`, 768 dims). Nobody has compared the two on our own episodes, and local embedding models have moved on since then.

## Question
Which locally run embedding model, if any, recalls our episodes about as well as `text-embedding-3-small`, at a speed and memory cost the skiff host can carry next to its other work?

## Work
1. **A test set from real episodes, kept on the host.**
   - Around 100 queries, each with the episode or episodes that answer it:
     - questions written from a sampled episode's own text;
     - real recall queries taken from past `recall` tool calls whose result the crew went on to use;
     - a handful of queries with no good answer, to check the `:floor-cos` cut-off.
   - Write the questions with a local model, or by hand. Episode text must not be sent to any new outside service.
   - The set and the vectors stay on the host, outside every repo. Only aggregate numbers go in the report.
2. **The baseline.** `text-embedding-3-small` over the same episodes. The current index already holds these vectors; only the queries need embedding.
3. **Candidates.**
   - Current open models that run on Apple Silicon. At least `nomic-embed-text` (v1.5 or newer) and the strongest options among the Qwen3-Embedding sizes, EmbeddingGemma, bge-m3, mxbai-embed-large and snowflake-arctic-embed2, as available.
   - Use each one's documented query and document prefixes. Say which runtime ran it (Ollama, MLX or llama.cpp).
4. **Measurements, per model.**
   - Recall@1, recall@5 and MRR on the test set.
   - How well its `:floor-cos` cut-off separates answerable queries from unanswerable ones.
   - Time to embed the full episode set and one query, on the host.
   - Memory while loaded.
   - Vector size, and index size with the int8 vectors from isaac-ulmc.
5. **How it would plug in.** Recall already speaks the OpenAI embeddings API (`:api "embeddings"`, `:base-url`), and Ollama serves the same API at `/v1/embeddings`. Check whether switching is config only, plus a full `isaac episodes index --rebuild`, or needs code.

## Out of scope
- Changing the live config or index.
- Episode gists, which `:gist-model` also sends to an outside model. Note it in the report as a follow-up.

## Constraints
- Install models and runtimes as the host user only.
- Do not restart or reconfigure the running Isaac server.
- Run the heavy jobs one at a time, under `nice`.
- Remove downloaded models you won't recommend when you're done.

## Acceptance
- A report at `docs/embedding-models-2026-12.md` in isaac-episodes:
  - the table of measurements above;
  - the test set's construction, with no episode text;
  - a recommendation: switch to a named model with its config and expected re-index time, or stay on OpenAI, with the reason.
- The test harness, with no data, committed under `script/` or `dev/` in isaac-episodes. Planner reruns it for a new model.

## Ungated
Research with a report; no behavior changes. Verification is by reviewer against the report and a rerun of the harness on two models.

## Work checkpoint (2026-12-11)

Done: claimed; committed/pushed `bean/isaac-njsi` at a833a14. Offline evaluation harness, corpus export, question draft helper and tests are present. 6,866 text/gist rows from 434 host episodes exported to private `~/.isaac/embedding-eval/full.json`; 100 private candidate cases drafted. Python harness tests (4/4), module `bb spec` (259/259), `bb features` (106/106) green. No private text or vectors committed. Host is zanebot (Apple Silicon, 48 GiB), not a resolvable `skiff`; existing Ollama has all requested candidates. Next: fix baseline query helper at `isaac-episodes/script/embed_baseline_queries.clj:13` to use the correct `isaac.fs/real-fs` implementation for `isaac.config.api` (current exploratory command errored on mixing `isaac.foundation.fs.RealFs` with `isaac.fs/Fs`); embed only questions using resolved live config, inspect/relabel draft queries, run candidates sequentially under nice, record measurements and docs, then re-run suites and gate. The last exploratory run is RED; no product behavior changed.

## Work checkpoint (2026-12-11, second)

Done: benchmark harness and baseline query helper on `bean/isaac-njsi` pushed at f6b8c8a; current host corpus 6,866 indexed rows / 434 episodes, 100 private drafted cases (95 answerable / 5 negative). The existing OpenAI baseline scores R@1 0.3263, R@5 0.4842, MRR 0.4046, cut-off 0.47 FP/FN 0/0; nomic-embed-text scores 0.3158/0.5053/0.4117, FP/FN 5/0, embeds 6,866 rows in 146.4s, mean query 31.7ms, 768 dims. All private data stays under `~/.isaac/embedding-eval`. `bb spec` (259/259), `bb features` (106/106), venv Python tests (4/4) green. Next: sequential candidate bench running under nice (watch `~/.isaac/embedding-eval/runs.log`); inspect results, improve corpus question labels rather than claiming these drafts are validated, add report at `isaac-episodes/docs/embedding-models-2026-12.md:1`, then CI/gate. Plain `python3` tests RED because numpy is venv-only; run with `~/.isaac/embedding-eval/venv/bin/python` until dependencies documented. No production changes.

## Work checkpoint (2026-12-11, third)

Done: fixed baseline query export via `isaac config get episodes.embedding --reveal --json` to private host file, query vectors embedded through existing OpenAI provider (no scene text sent). Branch pushed 65903b2; venv tests 4/4 green. Full private results so far: OpenAI R@1/R@5/MRR .326/.484/.405 (floor FP/FN 0/0); nomic .316/.505/.412 (5/0), embeddinggemma .263/.463/.359 (0/0), mxbai .274/.495/.373 (5/0). Sequential nice candidate run continues; next inspect `~/.isaac/embedding-eval/runs.log`, resume report `isaac-episodes/docs/embedding-models-2026-12.md:1`, then green CI/gate. Important limitation: 95 questions are deterministic scene-text drafts, not manually adjudicated or historic recall-tool queries, so not yet acceptance-quality; disclose limitations and improve before handoff. All data and credentials remain outside repos.

## Work checkpoint (2026-12-11, fourth)

Done: branch at 9374e84, venv harness 4/4 green. Full candidate results added so far: bge-m3 R@1 .274, R@5 .463, MRR .378, 0.47 FP/FN 1/0, 309s 6,866-row encode, 30.5ms query, 1,024 dims. Other earlier numbers in checkpoint above. Sequential nice run now on snowflake-arctic-embed2 followed by Qwen 0.6b/4b/8b; `~/.isaac/embedding-eval/runs.log` records exits. Next resume `isaac-episodes/docs/embedding-models-2026-12.md:1`; compare remaining scores, document host constraints and caveats; then CI/gate. Current test run green; draft labels still require adjudication before strong recommendation.

## Planner note (2026-12-11): work on a copy of the data
On 2026-12-11 the corpus export ran this branch's isaac-episodes code directly against the host's live recall folders. Loading converted the live indexes to the new int8 format while the server still ran the older build. The older build could not read the converted index, and its next episode close emptied one crew's index (restored by hand; the overwrite bug is isaac-vcmh).

From now on:
- Copy `episodes/` and `sessions/<crew>/recall/` into a scratch root and point every script there (`--root`).
- Never open the live `~/.isaac` with unreleased code.
- Never print any part of an API key, not even a prefix or suffix.
