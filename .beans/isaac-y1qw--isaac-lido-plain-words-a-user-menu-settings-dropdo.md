---
# isaac-y1qw
title: 'isaac-lido: plain words, a user menu, settings dropdowns and host branding'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-07T15:23:22Z
updated_at: 2026-12-07T15:37:03Z
---

## Why

Micah, 2026-12-07: "I'd like to pull out all of the Lido deck metaphors from the app. So like anywhere where it says Lido or deck, where it talks about beach topics." Sign out and the settings gear sit loose in the top bar: "we need like a user menu that could just be in the top right. Sign out can be in there. Settings can be in there." The settings sheet lists every crew as a radio button and is long: "that could be a dropdown. And also the what to do with tool results could be a dropdown as well." The big "to <crew>" button in the composer does nothing in an open session. And each host names and colors its own page: "the title of the site should be a configuration… maybe we can have an icon as part of the config that would show up on the homepage."

## Design

**Plain words.** Nothing the reader sees names Lido or uses the beach/deck theme. Lido stays the module's name in code, URLs (`/lido/…`), config (`:lido`) and the token scope.
- Default title "Isaac" (`DEFAULT-TEXT :title`), shown in the top bar (`span.site-title`) and as the browser tab's `document.title`. The static `<title>` and the boot line in `index.html` say "Isaac" / "Starting…" until settings load.
- Sign-in heading: "Sign in". Sidebar heading "The deck" becomes "Sessions"; the "New chat" button says "New session".
- The sailboat drawing on the empty home screen goes; the host's icon (below) takes its place when set, else nothing.
- Rename theme class names: `deck-title` → `site-title`, `empty-deck` → `home`, `wave` → `dots`, `ship` gone. The `.lido` root class may stay.

**Branding config** (manifest schema: add `:icon` string and `:colors` map of string → string under `:lido`).
- `:lido :text :title` already exists; keep it.
- `:lido :icon`: a path under the Isaac root. `GET /lido/api/settings` reports `"icon": "/lido/icon"` when set (omitted otherwise). `GET /lido/icon` serves the file with a content type from its extension (svg, png, ico, jpg, webp); 404 when unset or missing. The route is public like the page shell (the operator lists it in `http.public`). The page uses it as the tab icon (`<link rel="icon">`) and on the empty home screen.
- `:lido :colors`: skin variable name → CSS color, e.g. `{"accent" "#2f6f8f"}`. Settings report it as `colors`. The page sets each as `--<name>` on the root element, overriding the skin. Names are skin variables without the `--`.

**User menu.** One button at the top bar's right end (a person glyph, `aria-label "Account"`) opens a small menu: Settings, Sign out (`button.user-menu-item`). `[:user-menu/toggle]` opens/closes it; Escape and a click outside close it; picking Settings opens the sheet. The loose gear and Sign out buttons go.

**Settings sheet**: two labelled `<select>`s:
- "Tool calls": Hidden, Collapsed, Expanded (still `[:tool-display/set]`).
- "New sessions talk to": "Host default" (with the host crew in parentheses when known), then each crew (still `[:settings/crew]`).
Both still save to the `lido_settings` cookie.

**Crew in the top bar.** An open session shows its crew in the top bar (`span.session-crew` with the avatar), next to the session's label. The composer's crew pill shows only while starting a new session, smaller (a chip, not a button-sized pill); its "Make my pick the default on this device" checkbox goes, since settings covers the default.

## Acceptance

- [ ] `isaac-lido` `features/branding.feature` and `features/user_menu.feature`: every scenario passes with `@wip` removed; `features/quiet_page.feature` "the page text has defaults when the host sets none" passes with `@wip` removed. The other features stay green.
- [ ] Specs cover: icon content types; `/lido/icon` 404 when unset and when the file is missing; settings omit `icon` and `colors` when unset; colors applied as root custom properties.
- [ ] `bb browser-spec` covers: the user menu opens and closes (click, Escape, outside click) and Settings opens the sheet; both dropdowns change the setting and survive a reload (cookie); the tab title and icon follow settings; host colors override the skin.
- [ ] One-time check: `grep -rniE 'deck|beach|wave|ship|lido' src/isaac/lido/ui/views.cljc resources/isaac/lido/public/index.html` finds no text the reader sees (namespace names, `/lido/` paths and the `.lido` class are fine).
- [ ] `bb ci` green on isaac-lido.

feature-baseline: isaac-lido 73594d099285747d82dbd5a580d0fd7a38b714ad
feature-blob: isaac-lido features/branding.feature 0beade242b27987a86b067358599e29c3c13f2bf
feature-blob: isaac-lido features/user_menu.feature a5b9a66fd7d3241fff09547fcd06a6fa04bcc4af
feature-blob: isaac-lido features/quiet_page.feature 37a5463646496dea95a1c15907b7eb9770e7587f

## Landed on main (2026-12-07)

main-sha: isaac-lido fd6e0cd483db3e2f3d9a9f28c304529e1ec3e505

Verification: `bb ci` — 113 specs, 58 features, 100 browser specs; all green. `bb bean-gate verify isaac-y1qw` PASS on the landed main commit. Removed stale generated `quiet_deck_spec.clj` locally (untracked artifact from the renamed feature) before running features.
