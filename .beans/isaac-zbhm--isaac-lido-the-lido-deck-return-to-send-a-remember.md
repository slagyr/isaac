---
# isaac-zbhm
title: 'isaac-lido: the Lido deck: Return to send, a remembered crew, color, tool cards, fun'
status: in-progress
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-06T04:45:38Z
updated_at: 2026-12-06T05:05:55Z
---

## Why

Micah's feedback after the first real use: Lido works but feels static. "This is the Lido deck: I should feel relaxed, with fun around every corner." He approved a mockup (2026-12-05) of the look below: a day deck, a night cruise, and the phone view.

Decisions (2026-12-05, Micah):
1. Return sends, like the terminal agents. No Send button on desktop.
2. Talk to a default crew without picking one each time: the default is chosen in the page and remembered by the browser, not hard-coded.
3. Color and spinners while a crew works.
4. No placeholder widget.
5. Better tool-call UX: cards with a summary, a live status and a result you can open.
6. More fun, but relaxed: nothing loud.

## Design

### Server: tool calls (the scenario)

- `tool-call` events gain `"id"` (the call id, to pair with its result) and `"summary"`: one human line for what the call does. Known tools get a formatter: `fs__grep` → `grep "<pattern>" in <path>` (path defaults to `.`), `fs__glob` → `glob <pattern>`, `fs__read` → `read <path>`, `fs__edit`/`fs__write` → `edit <path>`/`write <path>`, `exec__run` → the command (first line, cut to 80 characters with "…"), web fetch/search tools → the URL or query. Any other tool: its name and its first string argument. A summary is at most 100 characters.
- `tool-result` events gain `"id"`, `"status"` (`"ok"` or `"error"`) and `"result"`: the start of the tool's output, at most 20 lines and 2,000 characters, with a `"…"` line when cut.
- Opening a session (`GET /lido/api/sessions/:id`) includes its tool calls in `messages`, in order, as `{"role": "tool", "tool", "summary", "status", "result"}` (pair each call with its result from the transcript; a call with no result yet has no status).

### Page

**Composer**
- Return sends; Shift+Return adds a new line; ↑ in an empty composer recalls the last message sent. No Send button on desktop; on a narrow (phone) screen a round send button is shown, since phones lack an easy Return.
- The composer is always enabled and focused on load, after sending, and after opening a session. With no session open, sending creates a session with the chosen crew and sends into it: no "New chat" step first.
- A crew pill in the composer, "to <Crew> ▾", opens a picker listing the host's crews, each with its color and initial. The chosen crew is remembered in the browser (localStorage) and used for new sessions; until one is chosen, the host default (`/lido/api/crews` `default`) is used. The picker has a "Make my pick the default on this device" checkbox (checked by default). Inside an existing session, the pill shows that session's crew and is read-only.
- The new-session form and its crew `<select>` are removed.

**Waiting and color**
- Each crew has a stable color derived from its name (a hash into a fixed palette of about 8 friendly hues that pass contrast on both themes). The color marks the crew's dot in the list, its avatar (a circle with its initial), its pill and its thinking indicator.
- While a turn runs: a three-dot wave in the crew's color with a rotating playful line ("Cordelia is fetching fresh towels…", "…mixing something with an umbrella in it", "…checking the horizon", about ten, using the crew's name); streaming text shows a blinking caret; the session's row in the list shows a small spinner; the tab title is prefixed with "● ".

**Tool cards** (replacing the tool chips)
- One card per tool call: an icon for the kind of tool (search, file, shell, web, other), the summary in monospace, a status at the right: a spinner with elapsed seconds while running, then ✓ (`ok`) or ✗ (`error`). Clicking the card toggles the result (monospace, scrollable), closed by default; an error card opens by default.

**Look: the Lido deck**
- Fonts: Fredoka (headings) and Nunito (body) from Google Fonts, JetBrains Mono for tool cards and code. (Load the fonts with a `<link>` in `index.html`; the page stays usable if they fail.)
- Day (light) theme: sand ground `#FBF4E8`, sidebar `#F4E8D3`, cards `#FFFDF8`, pool blue `#1E8FA8` (text-safe `#146C80`), coral accent `#E0663F`, ink `#1F2A30`, muted `#6B5A43`. User messages are pool-blue bubbles with white text; rounded cards (14–22 px radius).
- Night (dark, `prefers-color-scheme: dark`): navy ground `#0E1A2B`, sidebar `#13233A`, pool `#5CC8DD`, coral `#FF9B7F`, ink `#EAF2F7`, muted `#9FB3C8`, with a few softly twinkling stars behind the empty state.
- A header greeting by local time: "Morning / Afternoon / Evening on the Lido deck", with a small sun or moon icon (inline SVG, never emoji).
- Empty state (no session open): a small bobbing ship illustration, the greeting, a line in the default crew's voice ("Cordelia is at the rail, watching the wake. What's on your mind?"), the composer, and three starter chips that fill and send a prompt: "What did the crew get done today?", "Anything waiting on me?", "Surprise me".
- Friendly empty texts elsewhere (e.g. a list footer "Deck chairs stay where you leave them.").
- Nothing loud: no sound; every animation stops under `prefers-reduced-motion: reduce`. Text meets 4.5:1 contrast on both themes.
- Phone (narrow): the session list becomes a menu behind a button in the header; the conversation and composer fill the screen.

**Widgets:** remove the built-in "About Lido" placeholder widget (its manifest entry and script; keep a widget fixture for the specs). The widget panel shows only when at least one widget is configured.

**Handbook:** update the page section: Return to send, the crew pill and remembered default, tool cards, themes.

## Acceptance

- [ ] `isaac-lido` `features/messages.feature`: all scenarios pass with `@wip` removed. The other features stay green.
- [ ] Specs cover the summary formatter for each listed tool and the fallback, the 100-character cap, the result excerpt cut (20 lines / 2,000 characters), and pairing calls with results when a session is opened.
- [ ] `bb browser-spec` covers: Return sends and Shift+Return doesn't; ↑ recalls the last message; sending with no session open creates one with the chosen crew; the crew pill remembers its pick across reloads and falls back to the host default; a running tool card shows a spinner and settles to ✓/✗, and clicking it toggles the result; the thinking indicator shows while a turn runs and clears at turn end; starter chips send their prompt; crew colors are stable for a name.
- [ ] The "About Lido" widget no longer ships, and no widget panel shows when none are configured (checked once here, not as a scenario).
- [ ] The page has no Send button on a desktop-width screen (checked once here).
- [ ] The handbook's page section is updated.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 1f04dc13a53370ccc629fe98d60bc944e50ab86d
feature-blob: isaac-lido features/messages.feature a3d8020e2e04453109763fb75f2cfbf414327bcc


## Work checkpoint (2026-12-06)

Done: tool summaries/results and transcript pairing; composer/crew picker, cards, day/night CSS, empty deck, placeholder removal, handbook; @wip removed. Green: bb spec, bb browser-spec, bb features features/messages.feature. Branch bean/isaac-zbhm pushed at 8a9f808.
Next: tighten browser coverage for create-with-chosen-crew and error card; run bb ci and gate, land if green. Resume spec-browser/isaac/lido/ui/app_spec.cljs:101 and src/isaac/lido/ui/app.cljs:148.


## Held (awaiting planner, 2026-12-06)

Escalated by **scrapper**@bean-isaac-zbhm. Blocking: acceptance requires both removing the built-in About Lido script/manifest entry and keeping the other feature scenarios green, but features/lido.feature:24-30 and features/doors.feature:15-25 still require GET /lido/widget/lido/about to return 200. The implementation correctly removes the script and answers 404; `bb ci` has 2 failures, each expecting 200 and getting 404 in those scenarios. `bb features features/messages.feature`, `bb browser-spec`, and `bb spec` pass; `bb bean-gate verify isaac-zbhm` passes (contract only covers messages.feature). Cannot edit other .feature files under worker gate rules; planner must reconcile these legacy scenarios with the removal decision (and rebaseline as needed) before acceptance can be met. Implementation checkpoint is bean/isaac-zbhm at 8a9f808. Resume features/lido.feature:24 and features/doors.feature:15 once contract is corrected.

feature-baseline: isaac-lido a5b4b61f1e3a52766b8fdabd237f8f1f654a4e1f
feature-blob: isaac-lido features/messages.feature a3d8020e2e04453109763fb75f2cfbf414327bcc
feature-blob: isaac-lido features/lido.feature fe5c82a109f07fcdfda31657edadc51e7146af8c
feature-blob: isaac-lido features/doors.feature ca68af6d6eb7ebebac67485d7209e12e543bc9f1

## Planner note (2026-12-05)

Held because `features/lido.feature` and `features/doors.feature` fetched the About Lido widget's script, which this bean removes. Both scenarios are rewritten on isaac-lido main (a5b4b61) without it: the widget list scenario only checks the JSON list, and the doors scenario checks the widget door with a widget that isn't there (404, not 401). Re-baselined over all three features; carry on from the bean branch.


## Landed on main (2026-12-05)

main-sha: isaac-lido e79374d30c8f28a03fc1791e984c006606a28db6

Validated `bb ci` (72 specs, 19 features, 55 browser specs; all green), and `bb bean-gate verify isaac-zbhm` passed on the squash commit. The planner-rebaselined widget scenarios are active. Browser coverage now checks the chosen crew in the creation request, starter prompt in the message request, and success/error card interactions.
