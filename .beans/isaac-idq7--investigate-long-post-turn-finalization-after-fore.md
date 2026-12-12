---
# isaac-idq7
title: Investigate long post-turn finalization after Foreman reply before session release
status: todo
type: bug
priority: high
created_at: 2026-12-12T00:46:29Z
updated_at: 2026-12-12T00:46:29Z
---

Observed on deployed host 2026-12-11: `tono-feature-ton-639` durable turn `38276c3d` logged `:turn/ended :ended-by :cycle-limit` at 18:26:19Z, but durable request did not finish and release its session until 19:00:30Z. Foreman reply observer signaled conflict by 18:26:23Z, submitting alert `19b76db9` at 18:26:32Z. Another turn was submitted at 18:26:49Z. Both were blocked while `38276c3d` remained `:running`; not a lost idle-session queue wake. Find the exact blocking finalization step (observer, continuation, pool release, marker cleanup, or other), add timing/instrumentation and an isolated failing test, and fix it without starting simultaneous turns in the same session. Evidence: ~/.isaac/logs/server.log lines ~87761-93591, ~/.isaac/turns/{38276c3d,19b76db9,05c9c68e}.edn, ~/.isaac/foreman/tono-feature/ton-639.events.ednl. Related: isaac-asa1.
