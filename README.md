# academic-ingest-app

Cross-component process upgrades for this uploader and the companion local
ops app are recorded in
`C:\Users\dad\Documents\MAC-APPS-LOCAL-OPS\academic-ingest-ops\FEATURE-PROCESS-IMPROVEMENTS.md`.

A mobile-friendly web portal for staging the inputs to Chris's weekly
**Academic Ingest** process (the "KIDS: acad & rec" claude.ai Project
workflow - Workflow Spec v5.0). Chris uploads newsletters, teacher
app-post screenshots, homework scans, report cards, benchmark reports,
and one-off forms as they arrive through the week, tags each with which
child and what kind it is, then marks the batch "ready." A Claude Code
session later reads the ready batch and does the actual drafting
(changelog, position maps, weekly plan sheets) - **this app only stages
and tags files; it never does that drafting itself.**

The full process this app feeds is documented in the vault at
`APP TEMPLATES/academic-ingest/Academic Ingest Process.md` (§6 covers the
automation assessment this app is the first step of). If you are an AI
coding assistant picking this repo up with no memory of prior sessions,
this file plus [`AGENTS.md`](AGENTS.md) are meant to be everything you
need to work on the app itself.

## Architecture

- **One file, no build step.** `index.html` is the entire app: HTML + CSS
  + vanilla JS inline. Same pattern as `ignite-trip-app`,
  `missionbudget01`, and `budget-ingest-app` - see
  `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` in the vault for the
  reusable process this is built on. This app deviates from that process
  in one deliberate way - see **Access control** below.
- **One batch per child, fully independent (v2, 2026-11-30, Chris's
  request).** `STATE.batches.ISAIAH` and `STATE.batches.LILY` are two
  separate in-progress intakes - a top-level Isaiah/Lily switcher picks
  which one the UI shows. Chris can finish and mark Isaiah's week ready
  while Lily's is still being staged (or vice versa) - matches a real
  documented pattern where one child's newsletter often arrives before
  the other's. A file no longer carries its own "which child" tag - the
  child is implicit in which batch it was uploaded into. Each batch also
  carries `weekOf` (the Monday of the plan week) and `sessionType`
  (`'new'` = starting that week's ingest fresh, `'supplemental'` = adding
  to a week already started - Chris's own framing). Files get picked,
  tagged (what kind), uploaded one at a time, then the batch is marked
  "ready" for a Claude Code session to pick up. "Start over" deletes that
  child's batch's files from Storage (so nothing billable lingers) and
  clears the metadata - only do this after a Claude Code session has
  actually consumed the batch.
- **Realtime Database for metadata, Cloud Storage for the actual files.**
  Dedicated Firebase project `academic-ingest-app` (not the shared
  `mcdonald-dashboard-01` / `mcdonald-budget-01` projects). Metadata lives
  at `academic/ingest/ISAIAH` and `academic/ingest/LILY` in the Realtime
  Database (two independent nodes, schema version 3); file bytes live
  under `academic/<CHILD>/<batch>/<fileId>-<name>` in Cloud Storage.
- **Every file has a Floor (v3, 2026-12-01, Chris's request).** `'ingest'`
  (default - the Weekly Academic Ingest flow: newsletter/scan/report
  card/etc.) or `'enrichment'` (the separate Academic Enrichment/RPG
  floor - deliberately simple: just an optional source URL plus the
  uploaded file as a backup copy, no further categorization here. "A
  separate process will review the details loaded into the Academic
  Enrichment file," per Chris - this app doesn't try to sort that out).
  Each file also carries a `date` (defaults to today, always editable,
  on every type) - this is the file's real content date, used for
  renaming on the way out, deliberately separate from `uploadedAt` (the
  real technical timestamp). This exists because the first real upload
  landed named for the *upload* day, not the newsletter's own date -
  Chris wants to choose it himself instead.
- **Hosting moved from GitHub-Pages-only to GitHub Pages + Firebase Hosting on 2026-12-06** — see **Hosting** below for the full history and the current official deploy target.

## Access control (read this before touching Firebase rules)

**Current state (2026-11-30): open rules, same as the rest of the
family.** `database.rules.json` and `storage.rules` allow read/write to
anyone with the path - no sign-in, matching `ignite-trip-app`,
`missionbudget01`, `budget-ingest-app`, and the dashboards.

This was a deliberate reversal, not an oversight - read the history
before changing it again in either direction:

1. **First built with real access control.** The uploads here can
   include Isaiah's and Lily's actual education records (report cards,
   benchmark/screener scores, conference forms), which the family's
   usual open pattern doesn't protect. Chris explicitly chose "add real
   access control" over "reuse the open pattern" when asked. The app
   shipped with Google Sign-In (Firebase Auth) and UID-restricted rules.
2. **Reverted same day, before Chris ever signed in once.** Chris:
   *"I'm not enabling authentication right now, so if that is just an
   arbitrary requirement that we set, it's not something that I meant to
   stand by."* Told explicitly that the only alternative to *some*
   Firebase Auth provider being enabled (even a bare minimum one) was the
   open-rules pattern, with the trade-off restated plainly, he chose open
   rules so the app could actually be used without a console step first.
3. **So:** the privacy trade-off (anyone with the Firebase path can read
   whatever's staged - including real education records - while it sits
   there before a Claude Code session reads it) is a known, deliberate
   choice, current as of 2026-11-30, not a gap to silently "fix." If this
   app starts handling something that makes that trade-off feel wrong in
   practice, raise it with Chris rather than re-adding auth unasked - the
   code for Google Sign-In + Auth is gone from `index.html` now (see git
   history), not just disabled, so re-adding it is a real rebuild, not a
   toggle.

**Cloud Storage requires the Blaze (pay-as-you-go) billing plan** on the
Firebase project as of late 2024 - see
<https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024>,
independent of the auth question above. Chris still needs to add billing
himself before Storage uploads will actually work (an AI assistant can't
enter payment details) - not yet done as of this revert. Realistic cost
for personal file volumes should be near $0/month on Blaze's free-tier
allowances, but don't assume that's still true without checking if usage
patterns change a lot (e.g. very large or very frequent scans).

## Setup

(Already done once, recorded here so it isn't redone by accident - see
`APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` §E for the general
version of this sequence.)

1. `firebase projects:create academic-ingest-app`
2. `firebase init database` - the one interactive step (region picker).
3. `firebase init storage` (same project) - Storage itself has to be
   switched on first at console.firebase.google.com/project/<id>/storage
   ("Get Started"), which is also where the Blaze (pay-as-you-go) upgrade
   prompt appears - see **Access control** above. Chris does this part.
4. `firebase deploy --only database,storage` - pushes `database.rules.json`
   / `storage.rules` (currently the open pattern - see **Access control**).
5. `firebase apps:create WEB "Academic Ingest" --project academic-ingest-app`
   then `firebase apps:sdkconfig WEB <App ID> --project academic-ingest-app`
   - paste the printed config over the `_config` block in the FB module.
6. Publish the repo (public, GitHub Pages needs that on the free plan) and
   enable Pages - confirm with Chris first, same as every other app here.

(An earlier version of this list had Google Sign-In and UID-restricted
rules as steps 4-6; that approach was built, then deliberately reverted
same day - see **Access control** above for why, before redoing it.)

## Hosting

**History:** from this app's creation through 2026-12-06, this app (both
`index.html` and `calendar.html`) was hosted exclusively on GitHub Pages
at `https://servicemac74.github.io/academic-ingest-app/`, and every doc
in this repo documented that as the only hosting path. On 2026-12-06, as
part of a fleet-wide move off GitHub Pages (Chris's call - one unified
hosting system, and getting away from needing public repos just to run
Pages), this app was also deployed to Firebase Hosting at
`https://academic-ingest-app.web.app`. Chris then asked to keep GitHub
Pages live rather than fully cut over, so as of this writing both URLs
serve the app in parallel.

The README/AGENTS.md pair that documented the GitHub-Pages-only era is
preserved unchanged, in this same folder, at
`README.archived-pre-firebase-hosting-2026-12-06.md` /
`AGENTS.archived-pre-firebase-hosting-2026-12-06.md`, for reference only.
**This file and `AGENTS.md` are the current, official instructions** -
don't follow the archived copies for anything hosting-related; they
describe a phase that has ended.

**Current state, going forward:**
- **Firebase Hosting (`https://academic-ingest-app.web.app`) is the
  official live platform.** Every code change (to `index.html` or
  `calendar.html`) should be deployed here:
  `firebase deploy --only hosting --project academic-ingest-app` from
  this checkout. Treat this as a required step, not optional - one
  command deploys both files.
- **GitHub Pages is decommissioned (2026-12-09).** Its source branch was
  switched from `main` to a new orphan branch, `gh-pages-decommissioned`,
  holding only a static notice page with no links or technical details -
  so `https://servicemac74.github.io/academic-ingest-app/` no longer
  serves the real app or points anywhere toward where it now lives.
  `main` is untouched and remains the branch Firebase Hosting deploys
  from. Do not repoint Pages back to `main` or otherwise revive it
  without checking with Chris first.
- See `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` in the vault for
  the dual-hosting process shared across the fleet, including the full
  registry of every app's URLs.

## PWA install — icon, manifest, title (2026-12-18, Chris's request)

Previously this app had no `manifest.json`, no icon links, and no
`apple-mobile-web-app-title` at all — "Add to Home Screen" on iPhone
fell back to a generic letter-tile icon and the raw `<title>` text.
Added as part of a fleet-wide pass adding proper installable-PWA
branding to every family app that didn't already have it (missionbudget01
already had this and only needed a title/caching fix; this app, the
meal-plan-dashboard, missiongotc-redhelm, and the McMCD tracker dashboard
all got it fresh):

- **New icon** (`icons/icon-192.png`, `icons/icon-512.png`): the
  original uploaded artwork (a red background, a yellow open-book icon,
  and the word "Acad" in white/black-outline bubble text) edited to read
  **"McAcad"** instead, then padded to a ~70%-content safe zone
  (uniformly centered on the 1024×1024 canvas) so Android's
  maskable-icon cropping doesn't clip it. The text edit is a Comic Sans
  Bold approximation of the original art's bubble font (same approach
  used for missionbudget01's "McBudget" icon) — close enough to sign off
  on, not a true regeneration from the original image tool.
- **`manifest.json`** (new file): `name` "McAcad - Academic Ingest",
  `short_name` "McAcad", `theme_color`/`background_color` `#15201C`
  (this app's own `--ink` CSS variable, so the install splash/status bar
  matches the app's actual look rather than the icon artwork's red).
- **`index.html`** `<head>`: `<title>` → "McAcad - Academic Ingest",
  plus `apple-mobile-web-app-title` ("McAcad"), `apple-touch-icon`,
  `theme-color`, and Open Graph tags (`og:title`/`og:image`/`og:url`
  pointing at the real Firebase Hosting URL) for correct link-preview
  behavior, same reasoning as missionbudget01's title/OG fix.
- **`firebase.json`**: added the same `Cache-Control: no-cache,
  max-age=0, must-revalidate` header on `/` and `/index.html` that
  missionbudget01 needed, applied here proactively so a future deploy
  doesn't appear to lag behind a cached copy for up to an hour.

Not yet confirmed on a real iPhone — verified locally (manifest valid,
both icon sizes load, all tags read correctly) and live via `curl`
after deploy, not via an actual "Add to Home Screen" test on-device.

## What this app does and doesn't do

**Does:**
- Lets Chris switch between Isaiah's and Lily's independent batches, set
  each one's week-of and session-type, and pick any number of files at
  once (PDF, PPTX, images - a phone photo included). Each file gets a
  Floor (Academic Ingest or Academic Enrichment), a content date
  (defaults to today, editable), and - for Ingest - a kind (newsletter,
  teacher app post, assignment scan, report card/conference form,
  benchmark/screener, form/letter, other); Enrichment files instead get
  an optional source URL. All of this before it's uploaded into whichever
  child's batch is active.
- Uploads each tagged file to Cloud Storage and records its metadata
  (name, size, path, child, type, note) in the Realtime Database, synced
  live the same way every other app in this family syncs.
- Lets Chris remove a staged file (deletes it from Storage too) before
  marking the batch ready.
- Marks a batch "ready" (a flag a Claude Code session checks for) and
  "starts over" (clears the batch and deletes its files) once that
  session has consumed it.

**Does not do (by design, v1):**
- **Any of the actual ingest reasoning.** Standards mapping, the
  Standing Snapshot, "if you only do one," divergence flags, the
  changelog/position-map/weekly-plan-sheet drafting - all of that is
  judgment work that stays with a Claude Code (or claude.ai Project)
  session reading the staged batch, per Workflow Spec v5.0's "ask, don't
  guess" discipline. This app does not call any AI model itself. See the
  vault doc's §6.3/§6.4 for why that boundary is deliberate, and the
  "Which automation shape" decision recorded in that page's Captured
  section (2026-11-30).
- **Reading the staged batch back out, and cleaning up after.** The
  Claude-Code-side script that pulls a ready batch's files out of
  Storage/Database, saves them somewhere durable, and only then deletes
  them from Storage (confirmed-download-before-delete, never blind) -
  see `academic-ingest-ops`'s own README/AGENTS for where that lands.
  Since the rules are open (no auth - see **Access control**), this
  script is a plain Node script against Firebase's REST API, no service
  account needed.
- **Writing its own history.** This app reads `academic/history/<CHILD>`
  (see "This week history card" below) but never writes it -
  `academic-ingest-ops`'s `pull-batch.js` writes those records, right
  before it clears a child's live batch. If that script stops running
  (or stops writing history), this app's "This week" card just stays
  empty - it has no fallback that reconstructs history from the current
  batch.

## Fields before file, and multiple files per entry (v3.1-3.2, 2026-12-01, Chris's requests)

Originally, `PENDING_FILES` only got an entry via the file picker's
`change` event - so tagging (Floor, date, URL, note) was gated behind
picking a file first, even though an Enrichment upload is often
"I have a link and a note, the screenshot comes later." Chris flagged
this on mobile specifically: picking a file first, then being asked
whether it's Ingest or Enrichment, felt backwards for the URL-first
case. Fixed (v3.1) with a second entry point: "+ Add item without a
file yet" (`addBlankPending()`) pushes a `{files:[], ...}` entry, and
`renderPending()` shows a file-attach `<input>` either way (blank-state
messaging when `files` is empty, names/total size once some are
attached) alongside the same Floor/date/URL-or-type/note fields
regardless of whether anything's attached yet. `uploadPendingFile()`
still requires at least one file before it will actually upload - this
didn't change the "link + screenshot together" design from v3, just the
order you're allowed to fill things in.

**Every `PENDING_FILES` entry holds a `files` array, not a single
`file`** (v3.2 - Chris's request: upload several screenshots of the same
Instagram post at once, tagging them all together instead of retyping
the same URL/note per screenshot). The per-entry `<input type="file"
multiple>` *appends* to `p.files` on each pick (so attaching more later
adds rather than replaces); `uploadPendingFile()` loops over all of
them, uploading each as its own independent Storage object/batch entry
(own `id`, own `storagePath`) via `FB.uploadFile()` called once per
file, but all seeded from that one entry's shared
floor/type/url/date/note. **The bulk "Choose Files" picker is
unchanged** - `handleFilesPicked()` still creates one pending card PER
file (each with its own single-item `files` array), since files picked
there are usually unrelated (a newsletter plus a scan plus a report
card) and shouldn't share tags by default. There's no per-file removal
within a multi-file pending card yet - "Remove" drops the whole card:
add that if Chris asks for it.

**Multi-file upload is SEQUENTIAL, not parallel** (v3.3, 2026-12-01 -
Chris's real batches run 10-14 screenshots at once). The first version
uploaded every file in a pending card via `Promise.all` - true parallel,
all-or-nothing: one flaky upload on a weak mobile connection failed the
*entire* batch, successful uploads included, with no way to retry just
the failure. `uploadPendingFile()` now uploads one file at a time
(`uploadNext()`, a self-recursing chain, not a loop with `await` - this
file has no build step so there's no async/await transpilation, keep it
written this way), committing each into the real batch (`b.files.push`
+ `FB.scheduleWrite`) and syncing to Firebase **as soon as it succeeds**
- a failure partway through leaves only the REMAINING files in
`p.files` for retry, with a count in both the error message and the
live "Uploading N of total…" button label. Verified with a real repro
(14 files, #9 forced to fail): files 1-8 landed in the batch
immediately, 9-14 stayed pending with a clear error, and re-clicking
the button finished the rest without re-uploading 1-8.

## Enrichment summary field (v3.4, 2026-12-01, Chris's request)

After his first real Enrichment batch (9 Instagram screenshots), Chris
flagged that Codex would have nothing to go on but the images themselves
and a short "Elf ideas" note - not enough to know *why* he picked them
or what should happen next. For `floor:'enrichment'` entries, the note
field is now a `<textarea>` (3 rows, `white-space:pre-wrap` on the
staged-file display so line breaks survive) with placeholder text
steering toward an actual summary - why these files, what the goal is
(an activity idea, inspiration toward a specific goal, just archiving).
Ingest-floor notes are unchanged (still a single-line `<input>` - those
are typically short by nature). This is preparation for Enrichment-floor
*processing* logic that doesn't exist yet (see README's "What this app
does and doesn't do" and the vault's `Academic Ingest Process.md` -
Chris's own framing: Enrichment should eventually read against "a
yet-created repository of goals, aspirations, and designs for future
enrichment for the kids," which hasn't been scoped, let alone built).
This field just makes sure the raw material for that future process
isn't lost at capture time.

## Tag-first field order (v3.5, 2026-12-02, Chris's request)

Chris's own words: *"I almost don't know what to actually put in... I
just feel like I shouldn't have to choose a file in order to start the
process of categorizing what it's going to look like."* The blank-start
flow already didn't require a file first, but the file-attach `<input>`
still rendered FIRST in the pending card, ahead of Floor/date/type-or-
URL/note - visually backwards from the "decide what this is, then
attach it" mental model, even though nothing was technically gated on
it. Reordered: each pending card now opens with a bold "1. WHAT IS
THIS?" label followed by all the tagging fields, then "2. ATTACH THE
FILE(S) - now, or whenever they're ready" with the file input last.
Same for the bulk "Choose Files" cards (file already attached, so this
is cosmetic there, but keeps both paths visually consistent). Verified
end to end - order renders correctly, full upload still works.

## This week history card (v3.6, 2026-12-02, Chris's request)

Chris wanted "a window into their overall learning experience" - a view of
what's been ingested/created for the week, without having to remember what
he already pulled. Scoped down to a buildable first piece: a read-only
**"This week"** card per child, listing every `pull-batch.js` run
(pulled date, week-of, session type, ingest/enrichment counts, and each
file's name/floor/type/note), newest first, with the current ISO week
(Monday start, `mostRecentMonday()`) highlighted.

Chris chose the architecture himself when asked "do we need to keep files
in Firebase to make this happen, or a realtime database that holds the
information": **Realtime Database records, not kept files** - the local
archive already preserves the real files, and keeping them in Firebase
longer than needed re-opens the privacy trade-off "Access control" already
settled against. So `pull-batch.js` writes a lightweight metadata-only
record to `academic/history/<CHILD>` (via `ref.push()`, non-fatal if it
fails - never blocks the real pull/cleanup) right before it clears the
live batch; this app only ever reads that path (`FB._initHistory()`,
`HISTORY` global, `renderHistoryCard()`). See `academic-ingest-ops`'s own
README/AGENTS for the write side. Two later pieces Chris named but hasn't
asked for yet, out of scope here: a "digest writeback" showing actual
*created* content (changelog highlights, due dates), and a
milestones/goals system spanning 2026-2027 - both need their own scoping
conversation before building.

## Calendar view (v3.7, 2026-12-03, Chris's request)

A second page, `calendar.html`, linked from the main page's header ("Calendar
→" / "← Upload"). Chris asked for "a calendar... where you can toggle on and
off certain kinds of events" after seeing the "This week" card, since he
wanted both kids on one view rather than switching tabs. It's a month-view
grid, **read-only** (it never writes to Firebase - same open-rules Database,
just listened to, never `.set()`/`.push()`'d from this page): one event per
file, from both `academic/ingest/<CHILD>` (the live staged/ready batch, if
any) and `academic/history/<CHILD>` (past `pull-batch.js` runs), placed on
that file's own chosen content date (`f.date`), not the upload/pull
timestamp. Toggle chips filter by child (Isaiah/Lily, each with its own
color) and by Floor (Ingest/Enrichment); clicking a day shows full file
details - name, floor, type, week-of, staged-vs-pulled status, note - in a
panel below the grid.

**The "Goals & milestones" toggle is a disabled placeholder, not a stub to
finish later without more design.** Chris's actual ask ("school-related
events, academic enrichment events, goals, timelines") turned out to include
a goal/milestone system meant to tie into goals already tracked in his
Obsidian vault *and* in the SharePoint MCD tracker - real cross-system
integration, not just another Firebase path this app could own outright. That
got split into its own scoping page rather than guessed at here: see
`APP TEMPLATES/family-goals-system/DISCO - 26.12.03 - goals, projects,
missions, tasks system scoping.md` in the vault. Don't wire this toggle up to
real data until that page says how vault/tracker tying actually works - it
may well mean this toggle's data doesn't live in this app's Firebase project
at all.

**Newsletter due dates (v3.8, 2026-12-03, built the same day it was
flagged):** the calendar used to only show *that a file was ingested* on a
date (e.g. "2 documents on Nov 30"), with no visibility into what those
files actually *say*. The drafting pass already extracted exactly this kind
of thing (Sheet 3 `Assignments`, the weekly plan's `MY DUE DATES` section) -
it just never got written anywhere the calendar could read. Fixed by adding
a third read-only Firebase listener, `academic/weekHighlights/<CHILD>`,
written by `academic-ingest-ops`'s new `write-week-highlights.js` (called
from `codex-ingest-prompt.md` step 11, publishing only Track 4's
**Confirmed** dated items - never "Window only"/"Not stated"). Rendered as
a gold "Due:" chip, visually distinct from the Ingest/Enrichment file
chips, with its own "From this week's newsletters" toggle (default on,
filtered by the same per-child Who toggle as everything else). See
`academic-ingest-ops/FEATURE-PROCESS-IMPROVEMENTS.md` → "write this week's
key dates to Firebase" for the full design, open questions (lookahead
window, stale-record cleanup - deliberately deferred, not blockers), and
the reserved-but-unused `sourceClass: 'task'/'goal'` values waiting on
`family-goals-system`.

## Mobile upload (read before assuming it "just works")

The file input (`<input type="file" multiple accept="...">`) deliberately
has **no `capture` attribute** - that's the version that gives iOS its
native Photo Library / Take Photo / Browse chooser, and it's the version
least likely to hit iOS's known bugs here. This isn't a design choice
with a better alternative; it's working around a real, long-standing,
still-apparently-unresolved WebKit limitation:

- **iOS Safari in standalone ("Add to Home Screen") mode has a
  long-standing bug where `<input type="file">` - camera capture
  especially - can fail to open at all,** while the exact same page
  works fine in a normal Safari tab. This is a platform bug external to
  this app's code, not something fixable here - see
  <https://bugs.webkit.org/show_bug.cgi?id=206219> and
  <https://developer.apple.com/forums/thread/129428>. Verified via web
  search 2026-11-30, not on a real device - a WebKit bug filed in 2017
  with recent (2024-2025) reports of the same symptom suggests it's
  still live, but confirm on Chris's actual phone before relying on
  this.
- **The fix is guidance, not code: use this app in a normal browser tab
  on iPhone, not a Home Screen icon.** The app shows this as an inline
  note under "Add files." Android Chrome doesn't have this problem.
- **Multi-photo camera capture doesn't accumulate on iOS** (each capture
  replaces the last) even outside standalone mode, per a 2025-era Apple
  Developer Forums report. Not a problem for this app's flow (one file
  tagged and uploaded at a time), but don't build a "take several photos
  in one camera session" feature on iOS without re-checking this.
- `webkitdirectory` and `showDirectoryPicker()` (folder-level access)
  aren't supported on iOS Safari at all - irrelevant here since this app
  never asks for a whole folder, only individual files.

## Known limitations

- No offline queue for uploads - if the network drops mid-upload, that
  file's "Add to batch" has to be retried once it's back.
- No duplicate-file detection - uploading the same newsletter twice
  creates two staged entries; remove the wrong one by hand.
- **No access control at all** - open Firebase rules, no sign-in. See
  **Access control** above for why this is the current, deliberate
  state, not an oversight.

## Known app slugs and projects (cross-reference)

See `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` §4 in the vault for
the full table across every app in this family. This app's row:

| App | Firebase project | Path | Access |
|---|---|---|---|
| `academic-ingest-app` | `academic-ingest-app` | `academic/ingest/ISAIAH`, `academic/ingest/LILY` (DB), `academic/*` (Storage) | Open (see **Access control** for history) |
