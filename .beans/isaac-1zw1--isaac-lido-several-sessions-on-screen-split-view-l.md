---
# isaac-1zw1
title: 'isaac-lido: several sessions on screen (split view, layouts 1-6, sidebar rail)'
status: in-progress
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-08T23:32:14Z
updated_at: 2026-12-08T23:33:14Z
---

## Why

Micah, 2026-12-08: "Multiple sessions visible at the same time… I'd like to be able to split the screen multiple times… give me a few layouts… all equally organized." Then: at most 3 columns and 2 rows (layouts 1, 2, 3, 4, 6). "The gutter on the left with the sessions and the crews should be expandable and collapsible." "The plus icon and the search icon are super small… Don't make the buttons bigger, just the icons bigger." On the mock-up: no header bars ("Those should be like floating icons… but then we need the X button"); empty slots and how a session gets into a slot needed answers. He approved the design below.

Prototype: `bb proto` → Proposals → Split view (`prototypes/split.cljs`, `split.css`, `split.html`). Pane transcript and composer there are the real views; the pane title pill, close button, layout menu, slot picker and sidebar rail are sketches to build for real.

## Design

**Layouts.** A layout button (grid icon) in the sidebar head beside + and search toggles a menu (`[:layout-menu/toggle]`) of `button.layout-option`s labeled 1, 2, 3, 4, 6. `[:layout/set n]`: equal grid, at most 3 columns × 2 rows (1 = 1×1, 2 = 2×1, 3 = 3×1, 4 = 2×2, 6 = 3×2). Picking a layout closes the menu.

**Panes.** The page state holds an ordered vector of panes and a focused index. Each pane is a full session: its own messages, draft, busy/ack, title editing, tool-run toggles, history paging, pinned/new-messages, command menu. One pane looks exactly like today's page.
- Growing the layout fills new panes, in order, with the reader's most recent sessions (the `:sessions` list order) that aren't already on screen; panes with nothing left to fill them are empty.
- Shrinking drops panes from the end (never the focused one; if it would be dropped, focus moves to the last kept pane).
- An empty pane shows `p.slot-heading` "Open a session here", the three most recent sessions not on screen (click opens there), and "+ New session with <default crew>". A newly emptied or added empty pane takes focus.
- `[:pane/focus i]`: clicking anywhere in a pane or typing in its composer focuses it. The focused pane is outlined.
- `[:session/open id]` opens into the focused pane; if `id` is already on screen, it focuses that pane instead (no duplicates). The sidebar marks sessions on screen.
- `[:pane/close i]`: the pane becomes empty; the layout stays.
- Stream events go to the pane holding their session (any pane, not only the focused one); events for sessions not on screen are dropped as today.
- `[:session/new]` / `[:session/new crew]` start a new session in the focused pane.

**Pane chrome, no header bars.** Each pane floats `span.pane-title` (with the crew dot and crew name, in a pill top-left; click to rename, as today's title) and a close button top-right (shown on hover and on the focused pane). The transcript pads its top so the pill doesn't cover the first message. Remove the page's top bar: Account moves to the sidebar foot (the user menu opens from there), the layout button lives in the sidebar head. With one pane the page looks like today's minus the top bar. At 6 panes, panes go compact (smaller text and padding, one-line composer that grows as you type).

**URL** (agent-lib UX: every refreshable page has a URL; the path names the page, the query how you look at it). `/lido/sessions/<focused>?panes=<id>,<id>…&layout=<n>`; empty panes are blank entries (`panes=a,,c`). One pane, layout 1 → plain `/lido/sessions/<id>` as today. `[:route/changed path]` accepts the query and restores panes, layout and focus. Layout, pane and focus changes `replaceState`; opening a session in a pane `pushState`s (Back returns to the previous grid).

**Sidebar rail.** `[:sidebar/toggle]` folds the sidebar to `nav.sessions-rail`: show-sidebar, +, search, layout and account icon buttons. The fold is remembered per browser (localStorage, wrapped in try/catch), not in the URL.

**Icons.** + and search become SVG icons ~1.3rem in the existing buttons (buttons keep their size). Layout and the sidebar-fold button match.

**Phone (≤760px).** Always one pane; the layout button is hidden; a URL with several panes shows the focused one.

**Prototypes.** Replace the Proposals → Split view sketch with a real "Split view" screen set using the real views (layouts 1–6, an empty slot, the menu open, the rail), and delete the sketch files.

## Acceptance

- [ ] `isaac-lido` `features/split.feature`: every scenario passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: fill order skips sessions on screen; shrink never drops the focused pane; opening an on-screen session focuses it; stream events reach a non-focused pane; send/draft/busy act per pane; URL round-trip including empty panes; one pane gives the plain session URL.
- [ ] `bb browser-spec` covers: layout change updates the URL; reload restores panes; the rail fold survives a reload; phone width shows one pane.
- [ ] Prototypes show the real Split view pages; the sketch is gone.
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 04e7efd0851a423424b369662e87b8b06ede10eb
feature-blob: isaac-lido features/split.feature c45187a9ed6bc6302c29d77525a8adeb7b71e42d

## Work checkpoint (2026-12-08)

Done: split pane state/actions, URL restoration, feature scenarios (8/8 green), specs (156/156 green), real pane/sidebar views and CSS; prototype sketch removed in favor of screen fixtures. Next: browser-spec is RED (148 examples, 1 failure): `opens the settings sheet and restores focus on Escape` expects the Account button but finds body. Resume at isaac-lido/src/isaac/lido/ui/app.cljs:432 and spec-browser/isaac/lido/ui/app_spec.cljs:469; then add browser tests for layout URL, reload, rail and phone, run `bb ci`, gate, and land. Implementation is uncommitted because latest browser run is red.

## Landed on main (2026-12-08)

main-sha: isaac-lido fe26d8e61042c58a0ffae28f2f4c6af2f5f558ce

Verified: `bb ci` after rebase — 163 specs, 95 feature scenarios, 158 browser examples; `bb bean-gate verify isaac-1zw1` PASS on the squash commit. The work checkpoint above records a previously red browser run, repaired before landing.
