---
# isaac-g2is
title: 'isaac-lido: a settings sheet stored in a cookie, and Gherkin highlighting'
status: completed
type: feature
priority: normal
tags:
    - lido
created_at: 2026-12-07T00:12:28Z
updated_at: 2026-12-07T00:20:58Z
---

## Why

Two requests from Micah, 2026-12-06:

1. "I do a lot of Gherkin. Can we get Gherkin text highlighting to work in Lido as well? … Let's not worry about [making it a plugin] too much." Code blocks highlight Clojure, JS, JSON, Python and shell only.
2. The tool-display choice (hidden / collapsed / expanded, from isaac-mo8p) is a "Tools" dropdown in the page header: "I don't want it just sticking out there. It should be behind some settings. Can we have settings that are stored as cookies?"

## Design

### Settings

- A settings button (gear icon, inline SVG, `aria-label="Settings"`) in the header opens a small settings sheet (a panel over the page on desktop, full width on a phone); Escape, the close button or a click outside closes it; focus moves into it on open and back to the gear on close.
- The sheet holds, for now:
  - **Tool calls**: Hidden / Collapsed / Expanded (radio group), the same three modes as today.
  - **New sessions talk to**: the remembered crew (the crew pill's default), with the host default as a choice.
- Remove the header "Tools" dropdown.
- Settings are stored in one cookie, `lido_settings`: URL-encoded JSON, `Path=/lido`, `Max-Age` one year, `SameSite=Lax`, `Secure` when the page is on https. Read on load; written on every change. On first load with no cookie, migrate the values the page kept in localStorage (`isaac.lido/tool-display` and the remembered crew), then remove those localStorage keys. The sign-in token stays in localStorage (it must not ride along on every request as a cookie).
- The server ignores the cookie (no server change).

### Gherkin highlighting

- In `isaac.lido.ui.markdown/highlight`, add Gherkin for fences tagged `gherkin`, `feature` or `cucumber`, and for untagged fences whose first non-blank line starts with `Feature:`, `Scenario:`, `Background:`, `Rule:` or an `@tag`.
- Tokens, reusing the skin's existing token classes (no new colors):
  - keywords at the start of a line, case-sensitive, English: `Feature:`, `Rule:`, `Background:`, `Scenario:`, `Scenario Outline:`, `Scenario Template:`, `Example:`, `Examples:`, `Scenarios:`, `Given`, `When`, `Then`, `And`, `But`, `*` → `tok-keyword`;
  - `@tags` → `tok-number`;
  - `"strings"` and `"""` doc strings (the whole block) → `tok-string`;
  - `# comments` (line starting with `#`) → `tok-comment`;
  - `<placeholders>` in steps and tables → `tok-number`;
  - table pipes `|` → `tok-comment` (cell text stays plain).
- Highlighting never changes the text (copying a block gives the original).

**Handbook:** the page section: the settings sheet, where settings are stored, Gherkin highlighting.

## Acceptance

- [ ] Specs (`markdown_spec`) cover each Gherkin token kind, the three fence tags, untagged detection (and an untagged non-Gherkin block left alone), doc strings spanning lines, and that the highlighted text round-trips to the original.
- [ ] Specs cover settings: reading/writing the cookie value, the localStorage migration (moves both values, removes the keys), defaults when nothing is stored.
- [ ] `bb browser-spec` covers: the gear opens and Escape closes the sheet with focus returning; choosing a tool mode updates the conversation and survives a reload via the cookie; the header has no Tools dropdown; a gherkin block renders keyword spans.
- [ ] The quiet-deck features stay green; `bb ci` green on isaac-lido.

## Exceptions

Specs and browser specs only; no existing feature scenario may change. New page scenarios and steps may be added if useful.

## Implementation (2026-12-06)

- `isaac-lido` branch `bean/isaac-g2is`, commits `91a2b8e` and `abb09be` (pushed). Gherkin highlighting, cookie-backed settings sheet, migration, styling, handbook and browser/spec coverage implemented.
- `bb ci` on isaac-lido: 105 specs / 50 feature examples / 92 browser specs, zero failures. Browser fixture's expected missing-widget console warning remains. Gate: `bb bean-gate verify isaac-g2is` exited 2 (`no feature-baseline: use the verify path`).
- Verifier: check the branch, including cookie behavior on `/lido`, sheet focus/overlay, and Gherkin highlighting. Implementation remains on branch; bean stays in-progress with `unverified` tag pending independent verification.



## Landed on main (2026-12-07)

main-sha: isaac-lido 86da619111f02a099929374f8f2c24fe489d834d

Verifier: bb ci on the clean bean/isaac-g2is worktree: 105 specs, 50 feature examples (including quiet deck), 92 browser specs, zero failures; squash tree equals the tested branch tip. Existing fixture ghost-widget 404 and unrelated test fixture thread exception appear in output. No feature files changed.
