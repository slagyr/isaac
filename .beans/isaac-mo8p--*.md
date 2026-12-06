

## Planner authorization (2026-12-06, Micah approved)

Three isaac-lido beans run at once (isaac-mo8p, isaac-sefp, isaac-cetc) and all edit views.cljc, actions.cljc, lido.css and feature-steps/isaac/lido/page_steps.clj. You may resolve rebase conflicts with any of them, or with isaac-2k7h (landed a45ce23): keep both sides' behavior, merge the step definitions into one page_steps.clj, and re-run bb ci and bb bean-gate verify before landing. This does not cover changing a baselined .feature file.
