---
# isaac-006r
title: 'isaac-agent + isaac-lido: session listings come from the index; session files are read only to build it'
status: in-progress
type: task
priority: high
tags:
    - agent
    - lido
    - performance
    - unverified
created_at: 2026-12-13T17:52:58Z
updated_at: 2026-12-13T19:07:11Z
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
