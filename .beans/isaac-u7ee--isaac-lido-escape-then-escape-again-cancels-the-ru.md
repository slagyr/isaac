---
# isaac-u7ee
title: 'isaac-lido: Escape, then Escape again, cancels the running turn'
status: draft
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-14T19:01:59Z
updated_at: 2026-12-14T19:01:59Z
---

Lido cannot stop a turn that is already running. Escape dismisses whatever is open (settings, the account menu, search, the layout menu, the slash-command menu, a title edit) and otherwise does nothing. The only sign a turn is running is the thinking line: "<Crew> is working · <elapsed>".

Micah, 2026-12-14: the first Escape should prompt to press Escape again to cancel the turn. Two consecutive Escapes cancel the turn.

## Decisions (2026-12-14, Micah)

- While a turn is running, the first Escape prompts "Press Escape again to cancel the turn."
- The next Escape cancels that turn.
- Consecutive means the next input. Another key, or a click, clears the prompt and does what that input already does. There is no timer.

## Decisions (2026-12-14, from the code)

- Escape keeps its current jobs and those presses do not arm cancel: settings, the account menu, search, the layout menu, the slash-command menu, and a title edit. Closing one of those and then pressing Escape is the first press of the cancel gesture, not the second.
- No running turn on the focused pane (`:busy?` false): Escape does nothing new. A message waiting in the queue is not the running turn.
- The prompt takes the place of the thinking line's "<Crew> is working" text while cancel is armed. The dots and the elapsed time stay. The prompt is not written into the transcript.
- Cancel is the existing operator cancel (isaac-jejt): stamp the turn marker `:cancelled`, and because Lido runs the turn in this process (`turn-executor` → `agent/dispatch!`), also interrupt it with `cancellation/cancel!`. Lido has no cancel route, so add one for the focused pane's session (`POST /lido/api/sessions/:id/cancel`). A cancel with nothing running is a no-op, same as `isaac sessions cancel`.
- Queued follow-ups stay queued. This stops the running turn only.
- When the turn ends, the prompt and the thinking line go away, the same as any other end.

## Out of scope

- A cancel button.
- Cancelling a turn in a pane that is not focused.
- Acceptance scenarios. This stays `draft` until those are written and baselined.

## Acceptance

Not written. When they are, the handbook's page section mentions Escape twice to cancel a running turn.
