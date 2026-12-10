# AGENTS.md — academic-ingest-app

For changes that affect how uploaded source files are classified or consumed
by the downstream ACAD workflow, consult the shared feature-upgrade record at
`C:\Users\dad\Documents\MAC-APPS-LOCAL-OPS\academic-ingest-ops\FEATURE-PROCESS-IMPROVEMENTS.md`.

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
7. **Any change to the shape of `STATE.batches[child]` or its `files`
   entries** requires, together, in the same change: a `SCHEMA_VERSION`
   bump, a migration function if old-shaped data could still be live in
   Firebase, and a note in README.md's data model section. (This already
   happened once, 2026-11-30: v1 was one shared `STATE.batch` across both
   kids with a per-file `child` tag; v2 split it into
   `STATE.batches.ISAIAH` / `STATE.batches.LILY`, each independently
   synced to `academic/ingest/ISAIAH` / `academic/ingest/LILY`, and
   dropped the per-file child tag since it's now implicit. v3,
   2026-12-01, added `floor` ('ingest'|'enrichment'), `url` (enrichment
   only), and `date` (every type, chosen content date, separate from
   `uploadedAt`) to each file entry - `type` is now only meaningful when
   `floor==='ingest'`. `loadLocal()` guards against a stale pre-v2 shape
   still sitting in a browser's localStorage - don't remove that guard
   without understanding why it's there.)
8. **Uploaded files are never re-tagged in place.** If a file's type was
   wrong, remove it (`removeStagedFile`, which deletes it from Storage
   too) and re-upload rather than adding an "edit tag" flow - keeps the
   metadata and the actual Storage object from drifting apart. If the
   file is in the *wrong child's* batch, same fix: remove and re-upload
   via the other child's tab - there's no "move to the other child"
   action either. **`removeStagedFile` must reset `status`/`readyAt` back
   to `'staging'`/`null` if it empties a `'ready'` batch** (fixed
   2026-12-01 - a real bug Chris hit in production: removing every staged
   file one at a time left a batch stuck showing "Ready for Claude" with
   zero files in it, since `markReady()` only guards *entering* that
   state, nothing previously undid it). Don't remove that guard.
9. **`startOver()` deletes every staged file from Storage for the active
   child only.** Don't call it (or wire a button to it) anywhere except
   the explicit "Start over" action with its confirm() - this is the one
   place in the app that's genuinely destructive and costs real (if
   small) Storage usage if skipped on an abandoned batch instead.
10. **Per-child independence is load-bearing, not incidental.** Each
    child's Database node, write-debounce timer, and stale-block check
    are tracked separately in the `FB` module (`_refs`, `_writeTimers`,
    `_lastSavedAt`, `_listenersOn`, all keyed by child). Don't collapse
    these back into single shared variables - that's exactly what v1 did,
    and it's what made "mark Isaiah ready without touching Lily"
    impossible.
11. **`calendar.html` is read-only, full stop - it must never call `.set()` or
    `.push()` against Firebase.** It only listens to `academic/ingest/<CHILD>`
    and `academic/history/<CHILD>`, the same two paths `index.html` owns and
    writes to; `calendar.html` is just a second view over that same data,
    not a second writer. Its disabled "Goals & milestones" toggle must stay
    disabled until `APP TEMPLATES/family-goals-system/DISCO - 26.12.03 -
    goals, projects, missions, tasks system scoping.md` (in the vault)
    answers how that data actually ties to the Obsidian vault and the
    SharePoint tracker - don't wire it to a guessed-at Firebase path.
12. **`academic/history/<CHILD>` is read-only from this app's side.**
    `HISTORY` (global, per-child array, newest-first) is populated only
    by `FB._initHistory()`'s listener - this app must never write to that
    path. `academic-ingest-ops`'s `pull-batch.js` owns the write, using
    `ref.push()` right before it clears the live batch, so Firebase keys
    each record by push ID - that's why `_historyArr()` just takes
    `Object.values()` instead of reusing `_fbArr()` (which only recognizes
    plain numeric keys). Don't fold `HISTORY` into `STATE`/`saveLocal()` -
    it's intentionally not persisted locally or bumped with
    `SCHEMA_VERSION`, since it's a passive mirror of another script's
    writes, not this app's own state.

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

## Hosting (see README.md for the full history)

As of 2026-12-06 this app is hosted at both `academic-ingest-app.web.app`
(Firebase Hosting, now the official platform - `firebase deploy --only
hosting --project academic-ingest-app` after any code change) and
`servicemac74.github.io/academic-ingest-app` (GitHub Pages, kept live at
Chris's request during the migration, auto-redeploys from `git push`).
The AGENTS.md/README.md pair from before this change is archived
unchanged, in this same folder, at
`AGENTS.archived-pre-firebase-hosting-2026-12-06.md` /
`README.archived-pre-firebase-hosting-2026-12-06.md` - don't follow it
for hosting; it describes a phase that has ended.
