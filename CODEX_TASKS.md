# CODEX_TASKS.md: work brief for ChatGPT Codex

Repo: `maxim10111/iblabs`. The whole app is one file, `index.html` (~1.5 MB, currently VER `2.0.3`, BUILD `208`). It is Maxim's IB revision app (paper tracker, Plan calendar, clock, Syllabus, Google Calendar sync). He sits his IB exams in **May 2027**.

## Read this first: guardrails

1. **Do only Section 1 (bugs).** Section 2 is DEFERRED until after the May 2027 exams. Do NOT build it, do not scaffold it, do not "prepare" for it.
2. **Order matters.** Fix in the order listed. Bugs that lose, duplicate or corrupt study data come first. Do one task at a time.
3. **One branch and one PR per fix.** Branch from the latest `main`, named `fix/<short-name>`. Never push to `main` directly. Keep each PR small and reviewable, with a description of cause, change and how you checked it.
4. **Bump the version in every PR:** in `index.html` raise `BUILD` by 1 (plain counter, e.g. `'208'` to `'209'`) and `VER` (`'A.B.C'`; C for a small fix). If several PRs are open, expect to rebase the numbers when one merges.
5. **Keep the Claude-only APIs exactly as they are.** The app runs only as a Claude artifact. Do not remove, rename, stub or "modernise" `window.storage`, `db.collection(...)`, `db.doc(...)`, `claude.use(...)` (connectors such as Google Calendar and Todoist), or the desktop-app hooks (menu bar, notifications). In a plain browser they will fail; that is expected. Do not add network calls: the artifact CSP allows only its own origin and Google Fonts. No external AI APIs, no new dependencies, keep it a single self-contained `index.html`.
6. **Keep data formats backward compatible.** Existing users' saved state (sessions, attempts, blocks, `cfg`, `cfg.gc`, spec docs, mocks) must still load. You may add optional fields; never rename, remove or reinterpret stored fields without a migration that is safe to run twice.
7. **Only Claude can publish the live app.** Merging does not change the live app. Maxim asks Claude (in his IB Labs project) to review and publish merged changes, and Claude checks them against rule 5. So keep diffs minimal and mention anything touching rule 5 in the PR.
8. **No drive-by changes.** No reformatting, restyling, redesign or refactors. Do not alter intentionally-kept behaviour (list in Section 3).
9. Because it is single-file and untestable outside Claude, verify by reading the code paths carefully and, where possible, with a headless Playwright/Chromium harness that seeds the global state `S`/`cfg` and calls `render()`, stubbing the Claude APIs. Say honestly what you could and could not verify.

## Section 1: open bugs (fix in this order)

### 1. Google Calendar sync duplicates, deletes and double-counts blocks (DATA-CORRUPTING, highest priority)
- **Report (Maxim, 2026-12-18, build 208, id `bmxsyfy3wr021`):** "Things were getting deleted when I moved them around, things were double counting. I had an Econ block that synced to gcal, and gcal synced it back to IB Labs so I ended up with 2 blocks at the same time, one just an 'other' event, not a subject block, and one a real IB Labs block."
- **Steps:** Settings, Plan & coach, turn on Google Calendar sync with per-subject calendars. Create an Econ block on Plan, let it sync, then drag/move it several times (including while a sync is running) and move the same block in Google.
- **Expected:** exactly one block per event. A moved block stays one block; nothing disappears; the Google copy never comes back as a separate "other" block.
- **Likely area:** `gcSync` (~line 20330), `gcDays`, `putEvent`, `gcRuleIn`, the `GC.busy` / `GC.own` / `gcPoke` machinery, the delete queue (`cfg.gc.del`), and the link fields on blocks (`gc`, `gch`, `gcx`, `gcc` = calendar the event lives in, `gcp`). Per-subject calendars (`cfg.gc.cals`) mean a move can be create-in-new-calendar plus delete-in-old; check the event is not pulled back from the old calendar before the delete lands, and that a pulled event whose id/hash matches a local block is adopted, not added as a new "other" block. Same-day-plus-start relink only matches unlinked "From IB Labs" events, so check it still works across the per-subject calendars.
- **History to respect:** builds 137, 143, 144 and 199 fixed earlier duplicate/drop causes (carry `gc/gch/gcx` over in the edit sheet, `GC.own` marking, merged delete queue, orphan re-adoption, 40-event link check rotation). Do not undo those; find the remaining race.

### 2. "Claude can't place spec point 4.1 for Econ" (wrong or missing syllabus match)
- **Report (id `bmxsy7vhtg4qz`, has a screenshot in the app database; Codex cannot see it):** "Why can't Claude place the 4.1, which is definitely a spec point for Econ." Probably a past-paper topic/spec chip for Economics where "4.1" (Econ HL section 4.1) is not matched or not offered, so it stays unplaced.
- **Expected:** a typed spec code such as `4.1` (also in a skill block `specs:`/`lost:` line) resolves to the Economics spec point 4.1 and links.
- **Likely area:** `specMatch` (~line 5822), `spAsk` (~line 5938), `SPTHRESH`, `spPicker`, `mkFromBlock` (parses the IB LABS RESULT block), and the Econ spec data (`econHL`). Check how codes like `4.1`, `4.1.1`, `AHL 3.8` are keyed for Economics versus the sciences, and that Economics codes with no sub-number resolve to a parent. Note: Claude-powered matching (`spAsk`) works only for the owner; the local lexical/code matching must handle a plain code without Claude. Ask Maxim for the screenshot/exact text if you cannot reproduce.

### 3. Monthly repeating tasks drift from the 31st to the 28th
- **Steps:** create a task repeating monthly on the 31st; complete it through a short month.
- **Expected:** it returns to the 31st (or month end) afterwards, not stuck at 28th.
- **Likely area:** Tasks repeat/next-date code. Needs a new optional stored field (the original day of month). Small; keep old tasks working.

### 4. Moving a Todoist-linked repeating task reverts at next sync
- **Expected:** the move sticks. **Constraint:** the app's connector permissions do not include Todoist's reschedule tool, so this may not be fixable in-app. Investigate; if it truly needs a new connector permission, say so in the PR and do not change permissions yourself. Lowest priority; skip if blocked.

### 5. Google repeating events with BYDAY lists, COUNT or interval import as one block
- **Behaviour:** `gcRuleIn` (~line 20001) turns "odd" rules (BYDAY lists like MO,WE,FR; COUNT; INTERVAL>1) into one block.
- **Expected:** import as proper repeats. **Caution:** needs real multi-day-of-week repeat support in blocks, which is a data-format decision. This is Maxim's call: raise it in the PR description or ask before changing the stored repeat format. Do not start it without confirmation.

### 6. Small polish items (low priority, do last, batch if trivial)
- Syllabus header/counts refresh after a rating only on full redraw; Case studies page re-renders on every click.
- Mini (menu bar) panel: rebuilds every minute, no Esc/inert background, over/paused colours, no "Take it now" for a planned break.

## Section 2: feature requests: DEFERRED until after the May 2027 exams

**Do NOT build any of these.** Standing rule from Maxim: no new features, redesigns or cosmetic changes before exams. Listed only so nothing is lost.

- **Grade estimates** (id `bmxrt0f0zfh8p`): per-subject decimal estimate (e.g. "Maths AA HL ~6.6") from paper scores against IB grade boundaries; a 7 interpolates to 8 at full marks, so strong 7s read like 7.4. Data is ready in the project files (`grade-boundaries/ib-grade-boundaries.csv`), not in this repo. Plan: bundle the data, match attempts, IB component weights plus recency, "approx" for gap years (2021, 2022, Nov 2025, mocks); show on Today subject cards and in Papers. On hold at Maxim's request.
- **Cumulative hours revised timeline** (id `bmxu5nrrx6bbs`): all subjects on one graph on Progress.
- **Mock paper interface the same as the regular past paper interface** (id `bmxu8ro347hz1`): Papers, Mocks tab to look and behave like the past-paper grid.

## Section 3: intentional behaviour: do not change

- Plan week view is a rolling 7 days (`cRoll`), one day per step.
- All-day Google events are skipped (the grid is time-based). Sync is throttled to 60s. `calPair` heuristic fallback stays; explicit `ev`/`sid` links win.
- AI coach and other Claude features are owner-only by design.
- Plan block layout, NO TIME band sizing, Lab card hover lift: leave as is.
- Push back never detaches one day of a repeating break.
- Maxim logs notes himself; never auto-write notes for him.
- Mocks count as their own paper type (`-MOCK`), not mixed with past papers.
