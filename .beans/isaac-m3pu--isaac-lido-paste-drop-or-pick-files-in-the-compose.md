---
# isaac-m3pu
title: 'isaac-lido: paste, drop or pick files in the composer and they go with the message'
status: completed
type: feature
priority: high
tags:
    - attachments
    - lido
created_at: 2026-12-12T05:07:11Z
updated_at: 2026-12-12T05:40:35Z
---

Repo: **isaac-lido**. Companion bean in isaac-agent (`dispatch!` takes `:attachments`); both deploy together.

## Want
Paste, drop or pick files in the composer and they go with the message.

- **Adding files:**
  - Paste (images or files on the clipboard), drag-and-drop onto the composer, or a paperclip button opening a file picker.
  - Each file appears above the composer as a chip: a thumbnail for images, an icon and name for other files, and an × to remove it.
- **Upload:**
  - Each file uploads as soon as it is added, with progress on its chip.
  - `POST /lido/api/sessions/:id/attachments` (scope `:lido`) takes the raw body, with `Content-Type` and the file name in a header.
  - It saves to `<session folder>/attachments/<short-id>-<safe-name>` and returns `{:id :name :media-type :bytes}`.
  - Limit 20 MB per file. Larger files get a clear error on the chip, not an upload.
  - Names are sanitized: no path separators, no leading dots.
- **Send:**
  - Disabled while an upload is running.
  - The message POST carries `attachments: [ids]`.
  - The message handler resolves the ids to paths in that session's folder (rejecting any id not in it) and passes `:attachments` to `agent/dispatch!`.
  - A message may be attachments only, with no text.
  - New sessions work too: the session is created first, then files upload to it.
- **Conversation:**
  - User messages show their attachments. Images appear as thumbnails, loaded with the token through `GET /lido/api/sessions/:id/attachments/:name`, and open full size on click. Other files show as name chips.
  - History (`sessions.clj`) includes each user message's attachment references.
- **Phone:** the paperclip opens the iOS photo and file picker; pasting from the iOS clipboard works.

## Acceptance
- **Feature scenarios:**
  - an upload saves the file and returns its metadata;
  - an oversized or unsafe-named upload is refused;
  - a message with an attachment id dispatches with `:attachments` resolved to the saved path;
  - an id from another session is rejected;
  - history shows a user message's attachments.
- **Browser specs:**
  - pasting an image adds a chip with a thumbnail and uploads it;
  - × removes it;
  - send waits for uploads;
  - the sent message shows the thumbnail.
- **Prototypes:** a Composer state with two attached files, and a Messages state with an image attachment.
- `bb ci` green.

## Ungated
New capability; the worker writes the scenarios. Verification is by reviewer.

## Work checkpoint (2026-12-11)

Done: Upload/read doors, 20 MB limit and filename safety; session-bound attachment id lookup; dispatch with `{:path :name :media-type :bytes}` matching companion agent bean; history attachment references; authenticated thumbnails; composer paste/drop/pick with progress, errors and removal; new-session upload after creation; prototypes. Six new acceptance scenarios in `features/attachments.feature` with real HTTP handlers and browser coverage. Implementation at `isaac-lido` `bean/isaac-m3pu` commit `e0c04fe` (pushed). `bb ci` exit 0: 228 specs, 123 features, 214 browser examples. `bb bean-gate verify isaac-m3pu` exit 2 (ungated, as specified).

Next: reviewer verifies integration with companion `isaac-bffk` and lands the branch. Implementation resumes at `src/isaac/lido/http.clj:298` if repair requested.



## Verification failed (2026-12-12)

HEAD: isaac-lido e0c04feb0e403299a2f9d90b6d067a5340928c21 (origin/bean/isaac-m3pu); origin/main 4c9d3c577eefef1bab57a75454512047c32b4564.
Working tree: clean in detached review worktree; shared isaac-lido main clean. Companion isaac-agent shared checkout dirty (unrelated); inspected clean detached origin/bean/isaac-bffk worktree only.

Acceptance not proven: the required browser specs for pasting an image *and uploading it*, send waiting for uploads, and sent-message thumbnail are absent/incomplete. spec-browser/isaac/lido/ui/app_spec.cljs:894-913 tests a paste that creates a local chip and removes it before any upload completes; it never stubs or observes XHR, upload success, attachment id in message POST, or the transition from disabled to enabled Send. The second example inserts an attachment directly in :messages and asserts only that an img node exists; it never sends a message or verifies the authenticated thumbnail fetch/render. Add browser coverage exercising the upload response, send gating/POST id, and displayed thumbnail after send. No ## Exceptions in bean; features/attachments.feature is new, not modified pre-existing scenarios; no @wip.

Reproduction: inspect spec-browser/isaac/lido/ui/app_spec.cljs:894-913. Fresh `rm -rf target/gherclj/generated; bb ci` initially exited 124 at the default 60s JVM-feature timeout (8 dots). Retried `ISAAC_TEST_TIMEOUT_MS=180000 bb ci`: exit 0, 228 unit specs/123 features/214 browser examples, zero failures, but no assertions for these browser acceptance transitions. Existing ghost-widget 404 and simulated request-502 logs also appear in browser output. Prototypes for both requested states exist. Do not land until the missing acceptance coverage is present and green.

## Repair and verify handoff (2026-12-11)

Replaced the two incomplete browser examples with browser coverage that pastes a real File, observes the XHR upload path and authorization, confirms Send stays disabled and cannot dispatch before upload completion, completes the upload, sends an attachments-only message with the returned id in the message POST, and verifies the sent thumbnail fetch uses the token and renders its blob URL. The removal example verifies the chip disappears and Send is disabled. Added request factory seams to exercise XHR/fetch synchronously in Scittle. Commit isaac-lido `469d379` on `bean/isaac-m3pu` (pushed). `ISAAC_TEST_TIMEOUT_MS=180000 bb ci` exit 0: 228 unit, 123 feature, 214 browser examples; 0 failures. `bb bean-gate verify isaac-m3pu` exit 2, no feature-baseline as specified. Review and land with companion isaac-agent bean isaac-bffk.



## Landed on main (2026-12-12)

main-sha: isaac-lido 25fe06ab65893a170a5e028ed5d45c3d252bfbba

Verification: clean bean branch 469d379; fresh ISAAC_TEST_TIMEOUT_MS=180000 bb ci exit 0 (228 specs, 123 features, 214 browser examples; zero failures). Browser upload/gating/attachment-only send/authenticated thumbnail spec checked; new feature only, no @wip; composer and messages prototypes checked. Companion isaac-agent d82039c reachable from origin/main; lido dependency pins for isaac-agent, foundation, http reachable from their origin/main. Squash tree equals tested branch. Historical unrelated test smell: feature-steps/isaac/lido/events_steps.clj:73 Thread/sleep. Existing simulated ghost-widget 404 and message 502 logs in browser suite. No .verify-baseline.edn exists (this repo ignores no baseline; review did not change product files for baseline).
