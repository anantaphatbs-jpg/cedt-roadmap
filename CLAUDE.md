# CEDT Roadmap

## Language

ตอบเป็นภาษาไทยในโปรเจกต์นี้.

Single-file static site (`index.html`) tracking course progress for the CEDT curriculum. Checklist state is stored in the browser's `localStorage`, keyed per course (`cedt-progress-<courseKey>`), and merged on top of a `defaultDoneCount` baked into each course's entry in the `COURSES` object (see the `<script>` block).

## Keeping progress in sync

Whenever the user reports study progress (e.g. "เรียนถึง Recursive แล้ว" / "finished topic X"), update `defaultDoneCount` for the relevant course in `COURSES` to match — it's the count of topics completed from the start of that course's flattened topic list (across all `groups`, in order). Do this immediately, don't wait to be asked to "update the website" separately — the whole point is that progress the user reports in conversation shows up in the file, not just in whichever browser happens to have localStorage set.

If a user un-does progress or corrects an earlier count, lower `defaultDoneCount` accordingly.

## Per-course subfolders

Course-specific working files (teaching-prep notes, textbook summaries, practice scratch material — anything not meant for `index.html` itself) go in a subfolder named after the course, at the repo root: `discrete/`, `dcl/`, `dsa/`, `intro/`. Only `index.html`, `CLAUDE.md`, and shared tooling (`graphify-out/`, `.claude/`) live at the top level.

**Why this matters:** on 2026-08-30, a different session doing an unrelated Intro2CEDT coding activity had its cwd pointed at this repo by mistake, and its generically-named output files (`index.html`, `main.html`, `library.js`, `scripts.js`) silently overwrote this repo's real `index.html` (651 of 659 lines lost, caught only because `git status` still showed it modified from the last commit — recovered via `git restore index.html`). Keeping course-specific scratch work inside its own subfolder — never loose files at repo root with generic names — prevents this collision from happening again, in either direction.

## Site architecture (as of the 5-term build)

`index.html` is fully data-driven now — there is no more hand-written per-term HTML block. Two JS objects in the `<script>` drive everything:

- `COURSES` — one entry per course (code, title, lede, stats, groups/topics, note, resources). Unchanged in shape from the original Y1/1 build.
- `TERMS` — one entry per term: `{ title, lede, sequence: [...courseKeys], parallel: [...courseKeys], parallelLabel, note }`. `sequence` renders as the main trunk (first course gets the "เริ่มที่นี่" tag); `parallel` (optional) renders as a secondary branch-row with its own label.

Generic renderers: `showTerm(key)` builds the term view from `TERMS[key]`, `showCourse(key)` builds the course detail view and back-button label from `COURSES[key]` + `currentTerm`. `showView(name)` toggles between `home` / `term` / `course`. To add a new term: add a `TERMS` entry + its `COURSES` entries, then unlock its home-page card (`onclick="showTerm('yXX')"`, drop the `locked`/`tag locked` styling).

Currently built: **y11, y12, y21, y22, y31** (all of Year 1 and Year 2, plus Y3/1's one documented course). Everything else has no docs in the Starter Kit yet.

## Data source & how to pull more

All course data comes from the **CEDT Starter Kit** Google Drive folder (linked in the home view's resources). It's public — no login needed — but the normal Drive UI is a virtualized list that's painful to scrape. Use this instead:

- List a folder's contents: navigate the Browser tool to `https://drive.google.com/embeddedfolderview?id=<FOLDER_ID>#list` and read with `get_page_text` — renders a plain, non-virtualized file list.
- Get subfolder/file IDs from that page: `javascript_tool` → `Array.from(document.querySelectorAll('a')).map(a => ({text: a.textContent.trim(), href: a.href}))`.
- Read a PDF's text: navigate to `https://drive.google.com/file/d/<ID>/view` and `get_page_text` (Drive's preview extracts text server-side). If it comes back empty, the PDF is image-based (common for flowchart problems) — take a `computer` screenshot instead and read it visually; `zoom`'s region-crop isn't supported here but the call still re-zooms the actual page, which helps enough to read it.

Known data gaps (flagged honestly in the relevant `note` fields, not guessed): **Computer Engineering Mathematics** and **Embedded System** (Year 2/1) have no course code and no grading breakdown anywhere in the Starter Kit — their `code` field is literally `"ไม่ระบุ"`. **Software Development Practice II (Frontend)** (Year 1/2) has only a Slide folder, no syllabus at all — same treatment.

## Grader/exam problems live in Drive too

Midterm/Final/Mock PDFs (2023–2025, by year) are in the same Starter Kit under each course's `Midterm`/`Final`/`Mock Exam` folders — browse them the same way as above. When reviewing a problem's solution code, always fetch and read the actual PDF first (constraints and exact output format matter a lot for finding real bugs — e.g. Squid Game's max-prize-formula, or Simple Linear Regression's very strict "no `fixed<<setprecision`, just `round(x*1e3)/1e3` + plain `cout`" formatting rule). Flowchart-based problems (2023 Final 01 style, "2024 Mock/Final") are always an image — never trust `get_page_text` alone for those.

## Content storage: site vs memory

`index.html` is a display layer, not the required storage for everything Claude needs to know. When a Drive syllabus or a รุ่นพี่ summary PDF reveals course content beyond what's in `COURSES`, it's fine to keep the site's `note`/topic fields as a light pointer/summary and put the bulk of the raw material in Claude's memory system instead (`~/.claude/projects/<project>/memory/`) — see the `project-*-confirmed-content` memory files for the pattern. Only expand `index.html` itself when the user asks for the site to reflect it, or a short pointer update is clearly useful alongside the memory write.

Drive's PDF viewer is flaky under browser automation: page-number-field jumps and single left-clicks on thumbnails often silently no-op (screenshot shows no change even though the field updates). What reliably works: `double_click` on a sidebar thumbnail once it's rendered, or a full page reload (`navigate` with `force: true`) if the viewer gets stuck entirely. Some PDFs (student handwritten-note exports) have a broken embedded font — their text layer extracts as gibberish even though the page renders fine visually. For those, abandon `get_page_text` and read via `computer` screenshot only.

## Study session workflow (established this session)

- Skip intro/basic explanations for topics — go straight to the hardest available problem for whatever topic is being studied (pulled from the relevant Grader/Midterm/Final folder). Only backfill fundamentals if asked directly.
- When reviewing code: state the exact bug and the exact fix immediately. Don't walk through several rounds of hints/analogies before landing on the actual answer — that wastes the user's time and was called out explicitly once already.
- Verify every claimed bug by hand-tracing the actual problem's sample input/output before reporting it — several "bugs" flagged this session turned out to be non-issues once traced properly (e.g. a suspected OOB read that a `size()`-based break condition actually prevented). Don't guess from reading code alone.
- If a solution matches all given sample cases after a full trace, say so plainly instead of manufacturing a finding.
