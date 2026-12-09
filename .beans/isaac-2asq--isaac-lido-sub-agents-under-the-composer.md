---
# isaac-2asq
title: 'isaac-lido: sub-agents under the composer'
status: in-progress
type: feature
priority: normal
created_at: 2026-12-09T21:47:18Z
updated_at: 2026-12-09T21:48:40Z
---

When a crew spawns sub-agents during a turn, Lido shows nothing until their results come back. The reader wants to see them: a little bot per sub-agent under the composer, spinning while it works, that opens the sub-agent's session when clicked.

## Design

The look is settled in the prototypes (Composer page, "Sub-agents at work" and "Sub-agents, some finished"). The view, `isaac.lido.ui.views/subagents`, and its styles (`.subagents`, `.subagent*` in lido.css) are already on main, rendered from `(:subagents state)` as `[{:id :label :status}]` under the composer form. Nothing sets that state yet.

- **Which sub-agents:** the child sessions whose `:parent` is this session (`:origin {:kind :subagent :parent <id>}`, as `isaac.agent.tool.subagent/spawn-tool` writes them).
- **Label:** the child session's title, else the first line of its task (its first user message), as session labels already work.
- **Status:** `running`, `done` or `failed`, from the child's turn (the sub-agent tool's own `unfinished?` / `child-state` say how).
- **Server, opening a session:** `GET /lido/api/sessions/:id` adds `:subagents`, the ones spawned in the session's latest turn.
- **Server, live:** when a child of a session the page follows starts or ends, the Lido stream sends `{:type "subagent" :session <parent> :subagent <child id> :label … :status …}`. Hook the sub-agent observer's start and end (`:subagent/started` / `:subagent/ended`), not polling.
- **Page:** the `subagent` stream event adds or updates the chip in the parent's pane state. Chips stay after the turn ends and clear when the next turn starts (`:message/send`, or a `turn-start` for that session).
- **Click:** `[:subagent/open id]` opens the child's session in a pane beside the parent: a single pane becomes layout "2"; with more panes, the child takes the next empty pane, else a new column up to 4 across, else replaces the least recently focused pane that isn't the parent. Its pane title is the label.
- **Sub-agent sessions stay hidden** from crew lists and search (crews.feature). This row is how the reader reaches them.
- Remove the "Proposal" marks on the two Composer prototype sections once it works.

## Acceptance

- The three @wip scenarios in `features/subagents.feature` pass, and their @wip tags are removed.
- Unit specs for the label and status rules, the stream event, chip clearing on the next turn, and the pane placement in `[:subagent/open id]`.
- A browser spec: a `subagent` stream event shows the chip with its spinner, and clicking it opens a second pane.
- The Composer prototype's sub-agent sections lose their Proposal marks.
- `bb ci` passes.

feature-baseline: isaac-lido 789572a9fc067e7a3613aeef5fd104dfcf1f4f27
feature-blob: isaac-lido features/subagents.feature 38bbfcf7ae2e38c43f0122850d921a51c3966c59

## Work checkpoint (2026-12-09)

Done: child API view/labels/status, live observer stream, pane chips/open action, fixture support, browser and unit coverage; removed @wip and prototype Proposal marks. `bb ci` green (183 specs, 3 targeted features, 175 browser specs), implementation committed f2c072a on bean/isaac-2asq.
Next: refine pane placement for full grids and preserve parent pane while focus is on another pane; resume at `isaac-lido/src/isaac/lido/ui/actions.cljc:317`. Then rerun bb ci and bean gate.

## Landed on main (2026-12-09)

main-sha: isaac-lido 323401d8262e30efad120540e95b009fbe755e12

Acceptance: `bb ci` passed after rebase (186 native specs, JVM features, 180 browser specs); `bb bean-gate verify isaac-2asq` passed against main squash. Child session metadata is loaded on GET, observer events update the composer chip, and clicking places the child in a neighboring pane. The browser spec exercises the spinner and click.
