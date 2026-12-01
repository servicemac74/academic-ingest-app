# AGENTS.md — academic-ingest-app

Model-neutral editing instructions for this repo. Applies to any coding
assistant (Claude, Codex, or otherwise). Read [`README.md`](README.md)
first for architecture/data-model/access-control; this file is the rules
for safely changing the code.

## Invariants — do not break these without understanding why they exist

All of this is implemented in `index.html`; search for the function name
to find it.

1. **Every write goes through `saveLocal()` + `FB.scheduleWrite()`.** Don't
   mutate `STATE` and skip either one - that desyncs the UI, local
   storage, and Firebase from each other, same rule every other app in
   this family follows.
2. **Never call `FB`'s internal write function (`_doWrite`) directly from
   a UI handler.** `scheduleWrite()` debounces (300ms) so rapid edits
   coalesce into one write.
3. **Firebase reads must go through `_fbArr()`** before being used as
   arrays - Realtime Database silently turns JS arrays into numeric-keyed
   objects on write.
4. **The `savedAt` guard (`_lastSavedAt`) stops a device from echoing its
   own write back to itself.** Don't remove it when touching the sync
   listener.
5. **No auth gate.** This app briefly had one (Google Sign-In, UID-
   restricted rules) and Chris deliberately reverted it the same day,
   before ever using the auth'd version - see README.md "Access
   control" for the exact reasoning and his own words on it. Don't
   re-add a sign-in requirement on your own judgment; if the data this
   app handles changes in a way that makes the open-rules trade-off feel
   wrong, raise it with Chris rather than silently rebuilding auth.
6. **`database.rules.json` / `storage.rules` are open** (`".read": true,
   ".write": true` / `allow read, write: if true`), same pattern as the
   rest of the family. This matches README.md "Access control" - don't
   "harden" it back to auth-restricted without Chris asking first,
   symmetrically with rule 5 above.
7. **Any change to the shape of `STATE.batch` or its `files` entries**
   requires, together, in the same change: a `SCHEMA_VERSION` bump, a
   migration function if old-shaped data could still be live in Firebase,
   and a note in README.md's data model section.
8. **Uploaded files are never re-tagged in place.** If a file's child/type
   was wrong, remove it (`removeStagedFile`, which deletes it from
   Storage too) and re-upload rather than adding an "edit tag" flow -
   keeps the metadata and the actual Storage object from drifting apart.
9. **`startOver()` deletes every staged file from Storage.** Don't call it
   (or wire a button to it) anywhere except the explicit "Start over"
   action with its confirm() - this is the one place in the app that's
   genuinely destructive and costs real (if small) Storage usage if
   skipped on an abandoned batch instead.

## Where things live (don't duplicate into this repo)

- The process this app feeds: `APP TEMPLATES/academic-ingest/Academic
  Ingest Process.md` in Chris's Obsidian vault.
- The local validator that checks the *output* files (changelogs,
  position maps) against Workflow Spec v5.0: `academic-ingest-ops` at
  `Documents/MAC-APPS-LOCAL-OPS/academic-ingest-ops/` - a separate,
  local-only Node script, not a web app, not in this repo.
- The reusable Firebase-web-app process (new project setup, rules,
  config wiring): `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` in
  the vault.

## Tooling available

- `gh` CLI is installed and authenticated (account `servicemac74`).
- `firebase` CLI (firebase-tools) is installed and logged in to the
  account that owns the `academic-ingest-app` Firebase project.
