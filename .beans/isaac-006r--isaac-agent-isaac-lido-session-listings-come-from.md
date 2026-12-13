---
# isaac-006r
title: 'isaac-agent + isaac-lido: session listings come from the index; session files are read only to build it'
status: completed
type: task
priority: high
tags:
    - agent
    - lido
    - performance
created_at: 2026-12-13T17:52:58Z
updated_at: 2026-12-13T19:55:05Z
---

Repos: **isaac-agent** (session store) and **isaac-lido** (listings). Agent lands first; Lido repins.

## Rule (Micah, 2026-12-13)
Session files are read to build the index, and to open one session. Every listing, count, filter and lookup across sessions uses the index. Session counts will keep growing, so nothing frequent may scale with the number of session files.

## Problem
`list-sessions` (`impl_common/read-sidecar-store`) uses `sessions/index.edn` only to find each session's folder. It then checks for and reads every `session.edn`.

Every Lido crew list, crew session list and full session list goes through it:
- **The skiff deployment:** about 6,000 sessions, about 1 s a request.
- **A smaller cloud host:** 2 cores, network storage, 3,876 sessions. 5 to 14 s a request, measured 2026-12-13. Lido spent most of its time loading.

Lido's full session list makes it worse. `sessions/label` reads each listed session's transcript for its first user line.

## Want
**isaac-agent:**
- **Index rows carry everything listings and selectors use:**
  - `:id :crew :updated-at :created-at :name :title :parent`;
  - `:origin` (at least `:kind`);
  - `:tags`;
  - `:preview`: the first user line, trimmed to 120 characters, set once when the first user message is appended.
- **Every write that changes one of these updates the row:** create, title change, tags, crew move, first message, delete.
- **`list-sessions` and `list-sessions-by-agent`** return entries built from index rows, with the same defaults `with-session-defaults` applies. They read no `session.edn` and no transcript.
- **`most-recent-session` and any other cross-session scan in agent** use the index the same way. Find them with grep (`list-sessions`, `read-sidecar-store`, `children*` on the sessions dir) and list them in the bean.
- **`get-session` (one session)** still reads its `session.edn`.
- **Backfill:** `sessions repair-index` (the only full scan) fills the new fields for existing sessions. An index missing them is backfilled once, on first use, and logs `:session/index-backfilled` with a count.
- **The flat (pre-crew) layout** stays supported through repair.

**isaac-lido:**
- **Every endpoint answers from index-backed entries:** crews, full session list, crew session list, search.
- **A session's label** comes from `:title`, else `:preview`, else the comm name as today. No transcript reads in any listing.
- **Search** matches id, title, crew and preview.

## Acceptance
- **isaac-agent, spec:** `list-sessions` over 3,000 sessions on the in-memory fs performs zero `session.edn` reads (count reads through an fs wrapper) and finishes in under 200 ms on the JVM.
- **isaac-agent, spec:** each write path above keeps the row's fields current (create, title, tags, crew move, first message, delete).
- **isaac-agent, scenario:** `sessions repair-index` backfills title, origin and preview for sessions written before this change.
- **isaac-lido, spec:** `crews`, `list-sessions` and `crew-sessions` read no transcript (count through an fs wrapper), and labels come from title or preview.
- `bb ci` green in both repos.
- Hail and cron selectors that pick sessions by tags or origin keep working (their existing features pass).

## Ungated
Performance with unchanged behavior; specs are the contract. Verification is by reviewer.

## Design note (Micah, 2026-12-13): the session store owns this
The session store abstraction (`isaac.agent.session.store.spi`, sidecar and memory impls) is responsible for answering cross-session requests efficiently. Callers never have to know how sessions are stored or avoid "silly" calls.
- **The SPI's listing operations are index-backed by contract.** That is documented on the protocol, and every impl honors it.
- **Add a listing query to the SPI** so callers stop fetching everything and filtering in Clojure: filter by crew, origin kind and parent; exclude sub-agents; newest first; with a limit and a count of the rest. Lido's crews, crew-sessions and list-sessions, and agent's own scans, move onto it.
- **No caller outside the store reads `session.edn` or walks session directories.** Add a spec or lint check that greps for it.

## Checkpoint (2026-12-13)

Done: Agent landed on main 746178676bbddc199602b4719e6bf2b77932a974 after 2440 green specs, 1077 green features (1 pending), JVM 3001-session index spec green. Index-backed sidecar/memory listings and query, writes, preview, repair backfill. Lido now repins agent main in deps.edn and bb.edn, lists via query, labels via title/preview, and `bb ci` green: 236 specs, 124 feature examples, 223 browser examples. Lido implementation checkpoint 4ec4117 pushed. Gate `bb bean-gate verify isaac-006r` returned exit 2, explicitly no feature-baseline.
Next: complete ungated handoff: Lido branch rebase/main check, keep implementation on bean branch; record test evidence and unverified tag on isaac main, push. Resume at isaac-lido/src/isaac/lido/sessions.clj:55; check agent listing spec at isaac-agent/spec/isaac/agent/session/store/sidecar_impl_spec.clj:94. Cross-session scans found: sidecar read-sidecar-store/list-sessions, most-recent-session, default-session, memory hydrate-all! (removed), Lido crews/list-sessions/crew-sessions/subagents, CLI list-all and filtered list; turn-markers* scans indexed turn marker paths plus legacy turn layout (not session.edn). Migration remains deliberate one-shot legacy layout walking.



## Verification failed (2026-12-13)

HEAD: isaac 28f2528d8d0597e294cf29b86e1993c6ddc8f2d7; isaac-agent 746178676bbddc199602b4719e6bf2b77932a974 (already reachable from origin/main); isaac-lido 4ec4117ba43ccf14bf1af88d22b916388a4fa9d4 (origin/bean/isaac-006r, rebases cleanly onto origin/main 5e5d958).
Working trees reviewed: clean detached review worktrees in both implementation repos; the shared isaac-agent checkout was dirty and was NOT reviewed.

Acceptance is incomplete despite green tests (`bb ci`: agent 2441 specs + 1077 features, 0 failures, 1 pending; Lido 236 specs + 124 features + 223 browser examples, 0 failures; targeted JVM sidecar spec 52 examples, 0 failures). Agent backfill is asserted only by a direct `repair-index!` unit spec at spec/isaac/agent/session/store/impl_common_spec.clj:161-174; the existing CLI spec at spec/isaac/agent/session/cli_spec.clj:35-46 only checks count and crew. No `sessions repair-index` scenario checks title, origin and preview as explicitly required. Add that scenario and run it. Lido acceptance explicitly requires counting transcript reads through an fs wrapper for crews, list-sessions and crew-sessions; the new spec at spec/isaac/lido/sessions_spec.clj:107-117 only redefines `store/chronicle-transcript` to throw. Add fs-wrapper read counting for all three endpoints. The design note also requires a spec/lint check that no caller outside the store reads session.edn or walks session directories; none was added in the agent commit (only store implementation and unit specs changed). Add and run that guard.

Do not mark completed or land Lido until these acceptance items have executable coverage. Agent main was already landed by worker; preserve that SHA and repin check (Lido pins 7461786, reachable from agent origin/main). Lido branch remains unlanded for repair. No feature files were changed on either implementation branch. Existing browser test output contains intentional HTTP 404/502 error logs; not introduced by this diff.

## Repair and verification handoff (2026-12-13)

Reviewer gaps closed: `features/session/cli.feature:424` drives `sessions repair-index` against old files and asserts title, origin and preview (focused scenario 1 example, 4 assertions). `spec/isaac/agent/session/cli_spec.clj:37` guards against session sidecar/directory access outside the store (migration is intentional one-shot exception). `spec/isaac/lido/sessions_spec.clj:107` counts session.edn/transcript reads via `fs/slurp` around listings, search, crews and crew-sessions on a sidecar store; zero reads.

Agent repair pushed on main `5efe36c3ba0d62cccf60dc5417d8149c140774ce` (prior landing `746178676bbddc199602b4719e6bf2b77932a974` remains ancestor). Lido repair `79f21fbaa063cf1967f14d717f056b577301a50d` pushed on `bean/isaac-006r`, cleanly rebased onto origin/main; pins prior agent main commit, still reachable from agent main. Both `bb ci` exit 0: agent 2442 specs, 1078 features (one pre-existing pending), Lido 236 specs, 124 feature examples, 223 browser examples. Gate exit 2: no feature-baseline; Lido remains on bean branch for reviewer landing.



## Verification failed (2026-12-13, second review)

HEAD: isaac 4d30a5036adf20be25b9313289c25acfc1a8af4e; isaac-agent 5efe36c3ba0d62cccf60dc5417d8149c140774ce (origin/main); isaac-lido 79f21fbaa063cf1967f14d717f056b577301a50d (origin/bean/isaac-006r). Working trees: clean detached review worktrees in both implementation repos; isaac main clean.

Acceptance fails for the memory SPI implementation when created without a persistence root. `memory.clj:294-332` computes and saves :preview only inside `(when root ...)`. Reproduce from isaac-agent at the reviewed main SHA:

`bb -e '(require (quote [isaac.foundation.nexus :as nexus]) (quote [isaac.foundation.fs :as fs]) (quote [isaac.agent.session.store.memory :as mem]) (quote [isaac.agent.session.store.spi :as store])) (nexus/-with-nested-nexus {:fs (fs/mem-fs)} (let [s (mem/create-store)] (store/open-session! s "beacon" {:crew "main"}) (store/append-message! s "beacon" {:role "user" :content "First light"}) (prn (select-keys (first (store/list-sessions s)) [:id :preview])) (prn (select-keys (store/query-sessions s {:search "First light"}) [:count :sessions]))))'`\n\nObserved `{:id "beacon"}` and `{:count 0, :sessions []}`. The first user line never enters the listing row for an unrooted memory store, so preview labels and preview search do not work. The bean requires every SPI implementation to keep listing fields current after the first message; fix the rootless memory path and add a covering spec. Do not land Lido until repaired and acceptance rerun. Agent already landed on main; Lido remains on its bean branch.\n\nReview checks: `bb ci` independently green in agent (2442 specs, 1078 features, one existing pending) and Lido (236 specs, 124 features, 223 browser examples); JVM sidecar spec 52 examples green. Existing Lido browser 404/502 error logs come from deliberate failure cases. Added CLI feature scenario has no prior scenario edits; Lido branch changes no feature files. Lido agent pins 7461786 are ancestors of agent origin/main.\n

## Rootless memory repair (2026-12-13)

Fixed rootless memory SPI listing preview/search: first user line is now captured in the session state even without a persistence root, and remains unchanged by subsequent messages. Added regression spec at `spec/isaac/agent/session/store/memory_spec.clj:48`: red before fix (`:preview nil`), green afterward (listing, search, first-message-only). Agent repair commit `838d6f6` pushed to `origin/bean/isaac-006r-repair`, based on agent main `5efe36c`; agent `bb ci` green (2443 specs, 1078 features, 1 existing pending). Lido `origin/bean/isaac-006r` remains at `79f21fb`, `bb ci` green (236 specs, 124 feature examples, 223 browser examples). Gate `bb bean-gate verify isaac-006r` exits 2: no feature-baseline. Both implementation branches remain unlanded for independent verification; agent earlier landed work remains on main. Lido pin `7461786` is an ancestor of agent main; reviewer should land agent repair first, then check Lido pin and land Lido.



## Landed on main (2026-12-13)

main-sha: isaac-agent 46134ff002beacbde697cc7a358c59b4b869ea6a
main-sha: isaac-lido ca202027e52cf8a8efc7f640d564b4dc0a56cbca

Verified by perceptor@verify-isaac-006r: agent bb ci 2443 specs / 1078 features (0 failures, 1 pre-existing pending), JVM sidecar index spec 52 examples green; Lido bb ci 236 specs / 124 features / 223 browser examples green, including after repin. Rootless first-message preview and search regression covered. Lido pins landed agent main. Prior agent main commits 7461786 and 5efe36c remain ancestors; earlier ungated CLI scenario addition was validated by the agent feature suite. Clean review trees. Existing intentional browser 404/502 logs only.
