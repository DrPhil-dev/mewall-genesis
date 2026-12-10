# My Life Wall — Project Context (mewall-genesis / years repo)

Read this before touching any code. Companion sections below cover: what the
product is, who's involved, the three-repo family, the code architecture, and
the current holding-point status.

## Current status — holding point as of 2026-08-22

Dr Phil has deliberately paused here: **"a working model with which most
people are happy"** has been reached, and this is being called a holding
point subject only to minor palette / bits-and-pieces changes, not active
feature work. Forward roadmap is intentionally undefined for now — work so
far has been reactive (test, screenshot, fix), and the plan is to gather real
feedback before deciding what's next.

**Known issues:**
- Fixed 2026-12-07 (commit `37b418e`): Life Book PDF export — squashed
  tall photos, near-empty pages before photos, stranded single lines, a
  page number on the cover, the misleading "Headers and footers" tip, and
  heading-only pages for empty years/chapters.
- Resolved 2026-12-08: "page numbers within edit mode" (flagged
  2026-08-22). The writing screen never showed page numbers; Dr Phil chose
  instead to put page numbers on the Life Book's Contents page.
  `fillContentsPageNumbers()` in `app.js` is injected into the book
  window. It lays out a hidden copy of the book in A4-sized CSS columns
  (same print rules, same Chrome layout engine), reads which column each
  chapter heading lands in, and fills the numbers in. The Print button
  waits for it, with a 15-second safety net. If the book's `@page` size or
  margins change, update the matching numbers in that function.
  The Contents also lists the Foreword and Afterword (when written), with
  their page numbers.
- Fixed 2026-12-08 (after printing Bob Lee's real 206-page book): the
  Contents numbers ran up to two pages out. Two causes:
  1. **Full-width photos were wider than the page.** Book photos have 12px
     side margins, so a 100%-width photo plus margins overflowed by 24px and
     Chrome silently shrank the whole book (~4%) when printing (192 pages
     instead of 206), while the measuring copy stayed full size. Fix: the
     book CSS caps `figure.memory-figure` at `max-width: calc(100% - 24px)`.
     **Never let anything in the Life Book be wider than the page** — any
     overflow triggers the same shrink and breaks the Contents numbers.
  2. **Rounding down.** Tiny layout rounding errors add up over a long book
     (Chapter 8 measured at page 136.9997 and was listed as 136). Headings
     always start a page, so the page is now `Math.round(...)`, not
     `Math.floor(...)`.
  Verified by printing: Bob's book (all 21 chapters), a chapters test book
  and a years test book (with and without full-width photos) all match the
  printed PDF at 100%–200% display scaling.
- Added 2026-12-10: spell checking in Australian English, using the
  browser's own built-in checker (no extra library). Dr Phil chose this
  over a bundled dictionary such as Typo.js, which would add ~0.5–1 MB and
  need its own underline handling. See "Spell checking" in the code
  architecture below.
- Fixed 2026-12-10: story titles were missing from the Life Book. Each memory's own title (`memory.title`) was
  saved but never printed. `createLifeBook()` now prints it as an
  `<h3 class="memory-title">` above the story (bold, 20px). The book CSS
  keeps a title with the story's first lines and never splits a wrapped
  title across pages (`break-after: avoid-page`, `break-inside: avoid`).
  `fillContentsPageNumbers()` measures titles too (`h2, .memory-title {
  break-after: avoid; }`), so the Contents numbers stay right. Untitled
  stories print as before. The Contents page still lists chapters only.
  Verified by printing Bob's 217-page book and a years test book: all 22
  Contents numbers match, all 108 titles print whole, none stranded.

**Verified state of the three-repo family as of this date:**
- `mewall-genesis` (this repo) and `mewall-genesis2` each received a large,
  matching "Upgrade" commit within a minute of each other (2026-08-22,
  ~16:48–16:49) — a ~786-line diff across `app.js`/`index.html`/`style.css`,
  the always-editable rebuild (see "Design decisions to preserve"). This
  was the finished output of a prior Claude (web/desktop chat) session,
  downloaded and committed via GitHub Desktop.
- `mewall-genesisbob`'s `app.js` was independently diffed against
  `mewall-genesis2`'s and found **byte-identical** — sync is currently
  intact, just arrived via a different trail of same-day commits ("Heading
  changes", "Endless button movements", "Buttons to match screens") rather
  than one `Upgrade` commit.

**"Refer a Friend" — confirmed, designed feature (2026-08-16):** a menu
button (`#referFriendButton`, `App/index.html`) opens the user's email
client via a `mailto:` link with a pre-written invitation subject/body,
signed with the sender's name if set (`App/app.js`, in the
`referFriendButton` click handler). Present identically in `genesis` and
`genesis2`.

**Invite email domain — intentional, not a bug.** The invite body links to
`https://my-life-wall.pages.dev` (the stale `My-Life-Wall` repo's demo
site), not `mewall.pages.dev`. Confirmed deliberate: John prefers this demo
over the "real" one for now. The actual eventual product is
**`https://mylifewall.com`** — Oren's separately-built commercial executable
version — and the invite link should point there once that's the live
release Dr Phil wants referred friends landing on. Update it then, not now.

(The `OLD 2026-08-22` folder and other stray zip directories previously
noted here were reviewed and deleted by Dr Phil — resolved.)

## ⚠️ File layout in THIS repo differs from the other two

Unlike `mewall-genesis2` and `mewall-genesisbob` (app files at repo root),
**this repo's live app lives under `App/`**: `App/app.js`, `App/index.html`,
`App/style.css`. The repo root also contains a separate, much larger
vision/planning document tree (`Architecture/`, `Blueprints/`, `Book/`,
`Engineering/`, `Specifications/`, `Founders_Journal/`,
`Architects_Notebook/`) — these are aspirational/future-scope documents
(a much bigger domain model than the current single-page app implements) and
are **not** the working code. Don't confuse them with the architecture
section below, which describes the actual running app in `App/`.

## What this is

My Life Wall (**mewall.pages.dev**) is a memoir/life-story application. A
person records their life a chapter or year at a time, writing, dictating, or
photographing their way through it, and it all gathers into a printable
**Life Book** at the end. It is being sold as a **desktop computer program**,
not a mobile app — design and testing effort should go into desktop layouts.
Mobile is a basic fallback only, not a priority, unless explicitly asked.

## People

- **Dr Phil** — creator of the app and the person you're working with.
- **John Koorey** — client, commercialising the product.
- **Oren** — developer building a separate commercial executable version.
- **Belinda Foote** — created the original hand-drawn quill-writer artwork
  used throughout the app (`quill-writer-left.png` / `quill-writer-right.png`).

## The three repos, and why each exists

- **`mewall-genesis`** — organises memories by **calendar year**, with the
  person's age shown alongside each year (calculated from their date of
  birth). This is the original structure: a life laid out the way a
  biography naturally runs, year by year.
- **`mewall-genesis2`** — organises memories by **chapter**, a
  user-named, freely-ordered container ("Central Police Station", "The Navy
  Years") rather than a fixed calendar year. This exists because not
  everyone's memories sort cleanly by year — some people think in eras,
  jobs, relationships, or themes instead, and forcing those into calendar
  years lost stories or made the wall confusing to navigate. Chapters solve
  that by letting the person define their own containers.
- **`mewall-genesisbob`** — a **live-testing deployment for a friend, Bob
  Lee**, running the exact same codebase as `mewall-genesis2` (chapters),
  seeded with Bob's own memoir content imported from a Word document into
  the app's JSON backup format. Not a fork or a mistake: it gives a real,
  long, multi-chapter, real-world dataset to test against, and gives Bob an
  actual working copy of the app to build his own book in. Because it's
  meant to stay an exact copy of `genesis2`'s code, it belongs on the
  "keep in sync" list — any future UI/behaviour change landing in `genesis2`
  should be ported to `genesisbob` too. `genesisbob`'s actual memory data
  (Bob's content) must never be touched by a code sync.

All three are real, live products/deployments, not one canonical version and
experiments. **Changes generally need to land in all three**, adapted for the
years-vs-chapters difference below. Test conversions from a friend's
Word-document memoir into the app's JSON format have also been done directly
against these repos as a secondary workflow (see "Other workstreams" below).

### The one genuine structural difference to respect

Everywhere else, the codebases are near-identical (same element IDs, same
file layout *within `App/` vs root — see file-layout note above*, same
functions) — but this one distinction is real and must never be collapsed:

| | mewall-genesis (years) | mewall-genesis2 / genesisbob (chapters) |
|---|---|---|
| Open function | `openYear(year, age)` — **two params** | `openChapter(chapterNum)` — **one param** |
| Heading subtitle (`yearAge` span) | Shows `– Age {age}`, genuine distinct info, always kept | Left empty — repeating the custom title here was found to be redundant with the title field below it, so it was deliberately blanked |
| Custom title storage | `settings.yearTitles`, via helper `getYearTitle(year)` | `settings.chapterTitles`, inline lookup |
| Last-opened tracking | `settings.lastUsedYear` | `settings.lastUsedChapter` |
| Wall bricks | No rename/mark-current tools — years are fixed by birth date | Has `.brick-tools` (pencil to rename, star to mark current) — pre-existing, chapter-specific, never touched during the floating-UI rework |

If a future change touches `openYear`/`openChapter`, or the heading area,
check both sides of this table before assuming the repos should end up
identical.

## Design decisions to preserve

- Every memory is always editable: no edit/read mode, no pencil step. A
  single shared editor once made the pencil jump to the wrong memory;
  per-memory editors (see below) removed that cause.
- Autosave, no Keep/Cancel; new memories stay drafts until they have
  content (see the editor-pattern section).
- Both floating columns are always visible on a story page. Record Memory
  is deliberately larger than the other buttons — it's the primary way in.
- Delete is a small icon in the memory card's top-right corner, not a
  full-width row (that cost space on small screens, once per memory).
- Heading has no "Memories:" prefix. This repo keeps "– Age X" because it's
  distinct information; the chapter repos blank the subtitle.

## Other workstreams
A secondary use case exists alongside the main app: converting a friend's
memoir from a Word document into My Life Wall's JSON backup format, then
generating a Life Book PDF from it. This has been done for real (a full
79-story, 11-chapter conversion for Bob Lee — see `mewall-genesisbob`
above), verified through the app's own Import Backup mechanism, with the PDF
generated server-side when browser print-to-PDF failed. (Browser print-to-PDF was fixed on 2026-12-07 — see the status note above.)

## Working principles — how Dr Phil likes this project run

- **Agreed-list approach.** Assemble and confirm a full list of proposed
  changes before implementing, rather than a drip-and-build style. This was
  explicitly requested after frustration with unexpected changes appearing
  without warning.
- **Explain before fixing.** When something breaks or a mistake is made,
  give a plain explanation of what went wrong before applying the fix —
  transparency over quiet correction.
- **Desktop-first.** This is sold as a computer program, not a mobile app.
  Don't spend effort on mobile breakpoints unless explicitly asked; a basic
  fallback is enough.
- **Verify before handing off.** Files should be syntax-checked,
  brace/tag-balanced, and ID-cross-referenced between JS and HTML before
  being considered done — a "looks right" pass isn't enough on its own.
- **Three-repo discipline.** `mewall-genesis`, `mewall-genesis2`, and
  `mewall-genesisbob` need to be kept in sync for shared code/functionality
  changes — `genesisbob` runs the same codebase as `genesis2` and should
  receive the same updates. The years-vs-chapters differences in the table
  above always need to be preserved deliberately between `genesis` and the
  other two, never accidentally collapsed. `genesisbob`'s actual memory
  data (Bob Lee's content) is never touched by a code sync.
- **Cloudflare Pages, not Workers.** Dr Phil uses Pages for deployment and
  has accidentally created unused Workers before through dashboard
  confusion — always confirm which product is actually being used if
  deployment comes up.

## Toolchain

- **Git workflow (decided 2026-08-22): Claude Code commits and pushes
  directly.** Once Dr Phil approves a specific change in chat, commit it
  with a clear message and push straight to GitHub — no separate GitHub
  Desktop review step needed for that change. This is a standing
  authorization for the push action itself; it does not extend to unrelated
  future changes, which still need their own approval in chat first.
  GitHub Desktop remains available for Dr Phil's own manual use any time.
- **Cloudflare Pages** for deployment. **Pushing to `main` on GitHub
  deploys automatically**: each site is connected to its repo and
  rebuilds shortly after each push, with no separate Cloudflare step, no
  `wrangler` and no config files in the repo. So a push is a live
  release. Confirmed 2026-12-10 by checking that each live `app.js`
  matched the just-pushed code exactly:
  - `mewall-genesis` → **mewall.pages.dev**
  - `mewall-genesis2` → **mewall-genesis2.pages.dev**
  - `mewall-genesisbob` → **mewall-genesisbob.pages.dev**

  To confirm a deploy, fetch the live `app.js` and compare it with the
  repo's copy. If a browser still shows the old version, a hard refresh
  (Ctrl+F5) fixes it. Step-by-step dashboard guidance is still helpful
  for anything beyond a normal push (settings, domains, rollbacks).
- **Claude Code (desktop app, Local sessions)** now set up against these
  repo folders directly — no more uploading/downloading files by hand.
- **Tiptap** is the rich-text editor library the whole memory-writing
  experience is built on.

---

# Code Architecture (applies to `App/app.js`, `App/index.html`, `App/style.css` in this repo)

A map of what the code actually looks like right now, so a new session can
orient quickly without reading every line first. Pair this with the project
context above for the *why*; this section is the *what* and *where*.

## File layout

Each of the three repos is a single-page app: three files, no build step, no
framework. **In this repo they live under `App/`** (see the ⚠️ note above) —
in `mewall-genesis2` and `mewall-genesisbob` they sit at the repo root
instead.

- **`index.html`** — all markup for every page/state (Home Wall, story view,
  Notes/Foreword/Afterword, setup, Menu, etc.), shown/hidden via a `.hidden`
  class rather than separate routes.
- **`app.js`** — everything, loaded as `<script type="module">`. Tiptap and
  its extensions are imported from `esm.sh` at the top.
- **`style.css`** — one stylesheet, custom properties in `:root` for the
  colour palette.

## The story page (where almost all recent work has happened)

`#yearView` (chapter repos call the open function `openChapter`, year repo
calls it `openYear` — see the structural-difference table above). Structure
inside it, top to bottom:

- `.year-top-row` → `.year-heading` (`#yearTitle` h2, `#yearAge` span)
- `#yearCustomTitleInput` — the year/chapter's optional custom title
- `.memories-section` → `#memoryList`, where every memory card is rendered

**Outside** `#yearView` but still part of the story page: the two floating
columns, `#floatColLeft` and `#floatColRight`. They're siblings of
`#yearView` in the DOM (not nested inside it), `position: fixed`, so they
follow the viewport as you scroll rather than the card.

## The per-memory editor pattern (the core architecture)

There is **no single shared editor**. Every memory card gets its own live
Tiptap instance, created by the `createMemoryEditor(container)` factory.
Key pieces:

- **`editor`** (top-level `let`) always points at *whichever instance was
  last focused*. The floating right column's buttons (bold, photo insert,
  alignment, etc.) act on this variable, not on a specific instance — that's
  what lets one shared toolbar work across many independent editors.
- **`activeCardEditors`** — a `Map` from memory object → its live editor
  instance, used to destroy instances cleanly on re-render.
- **`draftMemory`** — at most one at a time. A new "Record another memory" /
  "New Memory" click creates a draft object that renders as a live card but
  is *not yet* in `memories[selectedYear]`. It only gets pushed into the
  real array (via `commitMemoryChanges`) once it actually has text or an
  image. Leaving the page with an empty draft just discards it.
- **`scheduleAutosave(memory, cardElement)`** — debounced 600ms per memory
  (tracked in `autosaveTimers`, a `Map`, not one shared timer — important,
  since a single shared timer would let typing briefly in memory A then B
  silently drop A's change).
- **`flushPendingAutosaves()`** — called at the top of `renderMemories()`
  before destroying editor instances, so a pending change on a *different*
  memory than the one that triggered the re-render (e.g. deleting one memory
  while mid-debounce on another) is committed synchronously first rather
  than lost.

## Photo functions take an explicit target

`insertPhoto`, `setPhotoSize`, `removePhoto`, `ensureEditableEdges` all
accept an optional `targetEditor` parameter, defaulting to the shared
`editor` variable. Internal callers (paste/drop handlers inside
`createMemoryEditor`) pass the specific instance explicitly rather than
relying on the shared variable, since multiple editors can exist
simultaneously.

**Known-fragile spot:** `lastSelectedImagePos` (which photo is currently
selected, by document position) is only reset when focus moves to a
*different* editor instance (`if (editor !== instance)` inside the `focus`
handler in `createMemoryEditor`) — not on every focus event. This was a real
bug once: resetting on every focus broke
Small/Medium/Large after a single click, because a toolbar button's internal
`.focus()` call was wiping the just-set selection. If photo-size bugs
reappear, this is the first place to look.

## Floating column positioning

- **Right column** (`#floatColRight`) — formatting/photo/audio tools,
  vertically centred via plain CSS (`top: 50%; transform: translateY(-50%)`),
  since it needs to roughly track wherever you're scrolled to.
- **Left column** (`#floatColLeft`) — Home Wall / New Memory. Its `top` is
  set by **JavaScript**, not CSS: `positionLeftFloatColumn()` measures the
  real `getBoundingClientRect()` of the story card and the title input, and
  centres the button block in that actual gap. Runs on window resize and
  whenever `updateFloatColumns()` runs (chapter/year open, editor focus,
  text-style panel toggling). Do not replace this with a fixed CSS number —
  that was tried multiple times and consistently broke on different screen
  aspect ratios.
- **Left column layout and horizontal position (updated 2026-11-17).**
  Home Wall / New Memory / Arrange Stories sit as a **row** in the white
  space at the story card's top-left, level with the heading. Once the
  heading scrolls off screen, `positionLeftFloatColumn()` adds `.stacked`
  (back to a vertical column) and moves the column out into the empty page
  margin left of the card, so it never covers story text; scrolling back up
  restores the row. On Foreword/Afterword/Notes (left-aligned heading in
  that corner, no room inside) Home Wall always sits in that outside margin.
  The *left* value is now set by JS from the card's measured
  `getBoundingClientRect().left` (row: card left + 16px; outside: card left
  minus button width minus 14px, never less than 8px), because the story
  card and the Foreword/Afterword/Notes card are different widths and the
  old fixed CSS `calc()` put Home Wall over the narrower card's border. The
  CSS `calc()` remains only as a starting value. Screens 760px and under
  keep their own CSS position (JS clears the inline left there). The
  function also re-runs on scroll (once per animation frame).
- The right column's horizontal position still uses a CSS `calc()`
  anchored to the 900px card width.

## Foreword, Afterword, and Notes are Tiptap editors

Originally plain `<textarea>` fields with their own small floating mic
icon each. Dr Phil asked for the full story-editor treatment instead:
formatting toolbar, the shared floating right-column mic, and a Home-only
left column (no "New Memory" — that button only makes sense on a story
page). Key pieces:

- **`createProseEditor(container)`** — a lighter sibling of
  `createMemoryEditor`: same text-formatting extensions (StarterKit,
  TextStyle, FontFamily, FontSize, TextAlign, Link) but no `Image`
  extension and no drop/paste image handling, since these three pages
  never need photos. Both factories now share **`wireEditorFocusTracking`**
  (extracted from `createMemoryEditor`'s old inline focus handler) so every
  editor instance on the page — memory cards and these three — updates the
  same shared `editor` variable the floating toolbar acts on.
- **One persistent instance each** — `forewordEditor`, `afterwordEditor`,
  `notesEditor`, created once in `setupEditor()`, not per-render like
  memory cards. `showInfoPage()` calls `.commands.setContent(...)` on the
  relevant one each time you navigate to that page.
- **`toRichHtml(value)`** — content saved by the old textarea (plain text,
  including any already-imported backup — e.g. Bob Lee's real memoir in
  `mewall-genesisbob`) needs its paragraph breaks preserved when it first
  loads into the new editor, since a bare `\n` collapses in HTML otherwise.
  Detects plain text vs. already-rich HTML and wraps plain text into `<p>`
  tags; content the new editor saved is HTML already and passes through
  untouched. Applied on load (`showInfoPage`) and again at Life Book export
  time, so it's safe regardless of when a given piece of content was
  originally saved.
- **`scheduleProseAutosave(key, instance, statusEl)` /
  `flushPendingProseAutosaves()`** — same debounce/flash shape as memories'
  `scheduleAutosave` (600ms debounce, 1800ms "Saved" flash), but writes
  straight to a `settings` key instead of into the `memories` array. Flush
  is called at the top of `hideInfoPages()` (the one chokepoint both
  `showInfoPage` and `showWall` already went through before hiding these
  pages), so navigating away — or back to the same page — mid-debounce
  never silently drops the last 600ms of typing.
- **`.prose-mode` on `#floatColRight`** — toggled in `updateFloatColumns()`
  whenever Foreword/Afterword/Notes is the visible page. Hides the
  photo-tool buttons via CSS (`.photo-tools-group { display: contents }`
  normally, `display: none` in `.prose-mode` — the group's own dividers are
  wrapped inside it, so hiding it doesn't leave an orphan divider behind).
  `showEditorButton` ("New Memory") gets `.hidden` toggled the same way,
  since it's story-page-only.
- **`positionLeftFloatColumn()` and `getProseFloatSection()`** — the
  JS-measured left-column positioning (see below) now branches: on a story
  page it still measures the story card and title field; on one of these
  three pages it measures that page's own top and its `.foreword-hint`
  paragraph's bottom instead — same idea (centre Home in the gap above the
  actual writing area), generalised to whichever page is currently visible.

## Voice-to-text

There is one mic: the shared floating right column's
`recordAudioButton`/`stopRecordingButton` (title switches between "Record
memory" and "Record and transcribe" depending on whether you're in story
view or one of the three prose pages). `startRecording()` targets whichever
editor instance the shared `editor` variable currently points at —
`insertTranscript(transcript)` always inserts into it directly, since every
text field in the app is a Tiptap instance now. The old
`wireFloatingMic`/per-page mic icon and the textarea-splicing branch of
`insertTranscript` were removed as dead code once Foreword/Afterword/Notes
stopped being textareas (see above) — if you're looking for that pattern
from before 2026-08-22, it's gone, not hidden elsewhere.

## Spell checking

Uses the browser's built-in checker; there is no spell-check library.
Every Tiptap editor (`createMemoryEditor` and `createProseEditor`) sets
`editorProps.attributes: { spellcheck: "true", lang: "en-AU" }`, and
`index.html` has `<html lang="en-AU">` so the plain text fields
(name, book cover title/subtitle, year/chapter title) follow too. The
page only *asks* for Australian English: whether checking happens and
which dictionary is used is set in the person's browser (Chrome/Edge →
Settings → Languages, with English (Australia) added). If someone reports
no red underlines, or Australian spellings like "colour" being flagged, that's
the first thing to check. Don't add `spellcheck="false"` anywhere in
the writing areas.

## Things that are dead/legacy but harmless

- `.memory-content`, `.memory-card-title` CSS rules in `App/style.css` are
  unused: neither the story page nor the Life Book export emits them
  (`createLifeBook()` builds its HTML with its own inline `<style>`).
- `resetButton` is referenced in `app.js` but may not exist in every
  deployed `index.html` — guarded with an `if (resetButton)` check
  deliberately, don't remove the guard.

## Verification checklist to run before calling any change finished

1. `node --check App/app.js` — syntax (in genesis2/genesisbob the file is
   at the repo root: `node --check app.js`).
2. CSS brace balance (`{` count equals `}` count).
3. Every `getElementById("...")` in `app.js` has a matching `id="..."` in
   `index.html` (aside from the known optional `resetButton`).
4. HTML tag balance (div/section/button/span open vs close counts match).
5. If a function/element was renamed or removed, grep for its old name
   across all three files to confirm nothing stale is left calling it.
