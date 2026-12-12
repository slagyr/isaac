---
# isaac-m3pu
title: 'isaac-lido: paste, drop or pick files in the composer and they go with the message'
status: in-progress
type: feature
priority: high
tags:
    - lido
    - attachments
created_at: 2026-12-12T05:07:11Z
updated_at: 2026-12-12T05:07:52Z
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

Done: Lido upload/read doors, per-session file lookup, 20 MB validation, authenticated thumbnails, composer paste/drop/pick with upload progress and removal, message dispatch with resolved attachment metadata, history rendering, prototype states. Implementation committed and pushed on `isaac-lido` `bean/isaac-m3pu` at `8115622`. `bb ci` exit 0 (227 specs, 117 feature scenarios, 214 browser examples).

Next: write acceptance feature scenarios and real HTTP step definitions (feature-steps/isaac/lido/attachments_steps.clj:1); check multipart/binary fixture support in existing feature steps, run focused features and `bb ci`, then gate and ungated handoff. Review input validation and new-session upload flow in src/isaac/lido/http.clj:258 and src/isaac/lido/ui/app.cljs:315.
