# Sprint 2 refinement: subtasks

_15 December 2026 · status: ST1 to ST6 Ready, Sprint 2 · agreed by Rory, questions A to H all as recommended_

The working copy of this refinement is the Claude Doc "Task app: subtasks sprint refinement"; this file is its record in the repo.

## Summary

Subtasks (backlog 8.3) refined into six stories, about four days of build, all Ready for Sprint 2 after Rory's answers on 15 December. Nothing has been built yet.

- **Proposed as Sprint 2.** The Lunatask follow-ups (L1, L2) still wait on the spike's second run, so they move to Sprint 3 and are refined at the spike's close (question A).
- **Order:** the data model first, then moving tasks under a parent (which also converts your 13 "GitHub:" tasks), display, closing, fitting with duplicates and the review, and capture from indented lines last.
- **Two things found that the backlog item didn't say.** Pasted indented lines already arrive today, as separate tasks, so capture changes how existing pastes behave. And the paste dedupe would wrongly skip two steps with the same name under different parents.
- **No spike needed.** The one design unknown (drag onto a task clashing with drag to a quadrant) is avoided by starting with a "Move under" choice (question F).
- **Answered:** questions A to H, all as recommended, on 15 December.

## What the code does today

Read from the task-manager repo on GitHub at its last commit (5 November 2026, v0.6.0). Your PC copy may be ahead.

| Area | Today | What it means for subtasks |
| --- | --- | --- |
| Data model (`src/model.ts`, D3) | Flat tasks. Each phase added fields as optional, so older files load unchanged. | `parentId` is added the same way. Nothing is migrated. |
| Reading the file (`repairTask`, D18) | Odd fields are repaired, entries with no id or title are set aside and named in a banner, nothing is deleted. | A broken `parentId` is repaired to "no parent" and named, never dropped. |
| Capture (`src/capture.ts`, D9) | Every line is trimmed, so indentation is thrown away. An indented line arrives as its own top-level task. | Indented capture changes what an existing paste does. Flagged in ST6. |
| Paste dedupe (`captureMany`) | A line is skipped if a task with the same source, link and title exists. | Two steps called "Write tests" under different parents would be skipped. The key must include the parent. |
| Priority (`src/priority.ts`, D5) | Quadrant is worked out from `important`, `urgent` and the due date. `null` means not decided. | A step with no answers of its own can follow its parent (question B). |
| Duplicates (`src/duplicates.ts`, D4) | Suggests pairs among open tasks by shared words. | Must not pair a parent with its own steps. |
| Review (`src/review.ts`, D15) | Cards for unplaced, unnamed, overdue, missed, idle, overfull Do now. | A parent with recent step activity isn't idle. Steps following their parent aren't "unplaced". |
| Closing (`complete`, `drop`, `reopen`, `merge` in `src/tasks.ts`) | One task at a time, each undoable from the toast. | Closing a parent with open steps needs a question, with Undo covering all of them. |
| Lunatask (D7, D8, D19) | Mirrored read-only. Its API has no subtasks. | Grouping is local only. Nothing is sent to Lunatask (question C). |
| Tests | 195 Node unit and API tests in `test/`. No browser tests. | Display cases are hand checks unless browser tests are added (question G). |

The 13 "GitHub:" tasks are in your `tasks.json` on your PC, which I can't see, so ST2's conversion is checked there.

## Stories

Each test case says how it's checked: **Unit** or **API** (Node tests, run in CI), **Browser** (a browser test if you say yes to G, otherwise by hand with the steps given), or **By hand** (steps given).

### ST1: Subtasks in the data model and API (M)

**The job.** When a piece of work breaks into steps, I want each step stored as a task under one parent, so everything that works on a task works on a step. We'll know it worked when a parent and its steps survive a restart and an older `tasks.json` loads unchanged.

**Before and after.** Today every task stands alone. After, a task can carry `parentId`, and the API says how many of a parent's steps are done.

**What changes.**

- `src/model.ts`: optional `parentId?: string | null`, missing reads as `null`.
- `src/tasks.ts`: `create` and `update` accept `parentId`, with the one-level rules below. `listOpen` and `matrix` return `steps: { done, total }` on each parent (worked out, not stored, like quadrants in D5).
- `src/store/json-file-store.ts`: `repairTask` checks `parentId`.
- New decision entry **D20: subtasks are one level, and grouping is local** (the Lunatask decisions move to D21 and D22).
- `docs/data-model.md` and `docs/api.md` updated.

**The rules.** A task can't be its own parent. A parent can't itself be a step. A task with steps can't become a step. A step's parent must exist and not be merged.

**Test cases.**

1. Creating a task with a valid open `parentId` stores it, and the parent shows 0 of 1 steps done. **API**
2. An older `tasks.json` with no `parentId` anywhere loads, lists and saves with no change to any task. **Unit**
3. Completing one of three steps shows the parent as 1 of 3 done. **API**
4. `parentId` set to the task's own id answers 400 and changes nothing. **API**
5. Putting a task under a task that is itself a step answers 400. **API**
6. Putting a task that has steps under another task answers 400. **API**
7. A `parentId` that doesn't exist, or names a merged task, answers 400. **API**
8. Hostile input: `parentId` as a number, an object, an array or a 10,000-character string answers 400 (Q9's type checks). **API**
9. Hand-edited file: a `parentId` pointing at a missing task, or two tasks pointing at each other, are read as top-level tasks, named in the amber banner, and the file isn't rewritten until they change (D18). **Unit**
10. A parent with 500 steps lists in under 100ms. **Unit**

**Out of scope.** Steps of steps. Any change in Lunatask.

**Boundaries.** File safety (D18) holds: nothing is deleted or rewritten on read. Same-origin rules (D17) are unchanged.

**Dependencies.** None. Everything else in the sprint builds on it.

**Risks.** Renumbering the planned Lunatask decisions (D20, D21 in the Sprint 1 refinement) could confuse later reading. I'd note the renumbering in both places.

**Size: M.**

### ST2: Move a task under another, and convert the GitHub tasks (S)

**The job.** When I already have loose tasks that belong together, I want to put them under one parent, so the 13 "GitHub:" tasks read as one piece of work. We'll know it worked when the matrix shows one GitHub task with 13 steps instead of 14 tasks.

**Before and after.** Today the 13 steps and their parent sit side by side on the matrix. After, the edit panel has **Move under…**, which lists open top-level tasks by title as you type, and **Take out**, which makes a step a top-level task again. Both are undoable.

**What changes.** The edit panel in `public/app.js`. No new API route: it's a `PATCH` of `parentId` from ST1. The conversion of your 13 tasks uses the same `PATCH`, through a short one-off script that lists what it will move and waits for your yes (question H).

**Test cases.**

1. Move under: the task disappears from the matrix and appears under the chosen parent, whose count goes up by one. **Browser**
2. Take out: the step returns to the matrix in its own quadrant, and the count goes down. **Browser**
3. Undo after either restores exactly the previous state. **Browser**
4. The Move under list doesn't offer the task itself, any step, closed tasks, or (for a task with steps) anything at all. **Browser**
5. The conversion script, run with a sample file of 14 "GitHub:" tasks, asks which is the parent, then lists 13 moves, and changes nothing until confirmed. **Unit**
6. The conversion on your own `tasks.json`. **By hand**, steps:
   1. Back up `data/tasks.json` (the script does this first and prints where).
   2. Run the script and read the list of 13 titles and the parent it names.
   3. Confirm. Open the app's matrix.
   4. Success: one "GitHub:" task shows "0 of 13 done" (or however many are done), and the 13 no longer sit on the matrix.

**Out of scope.** Drag onto a task to move it under (question F).

**Boundaries.** Only your own `tasks.json` is touched, with a backup first. Nothing in Lunatask changes.

**Dependencies.** ST1.

**Risks.** The backlog says the review became 14 tasks, but not which one is the parent. The script asks you to pick the parent from the 14 rather than guess.

**Size: S.**

### ST3: See a parent's progress, and open its steps (M)

**The job.** When I look at the matrix, I want a piece of work to show once, with how far along it is, so the matrix stays readable and I can still see every step. We'll know it worked when a 13-step task takes one row on the matrix.

**Before and after.** Today each step is its own row. After, a parent shows "4 of 13 done" and opens in place to list its steps, each with its own complete, drop and edit. Only the parent sits on the matrix. A step shows there in its own right only when it's placed in a different quadrant from its parent, with "under: <parent title>" beside it.

**What changes.** Matrix, List, Day and Ahead rendering in `public/app.js`, and `styles.css`. A step that follows its parent (question B) takes its parent's quadrant. The user guide gains a "Subtasks" section.

**Test cases.**

1. A parent with 13 steps, 4 done, shows "4 of 13 done" on the matrix and in List. **Browser**
2. Opening the parent lists its open steps in their own order (oldest first), then done ones dimmed. **Browser**
3. A step following its parent doesn't appear on the matrix. Moving the parent to another quadrant moves the step with it. **Browser** and **Unit** (the placement rule)
4. A step placed in a different quadrant from its parent appears in that quadrant with "under: <parent>". **Browser**
5. A step with a day or time shows in Day and Ahead with "under: <parent>". **Browser**
6. Keyboard: → opens a parent and ← closes it (Enter stays "edit"), j and k move through open steps, and 1 to 4, x, d and e work on a selected step as on any task. **Browser**
7. Hostile input: a parent or step title containing HTML shows as text. **Browser**
8. A parent with 200 steps opens without the page stalling (under 200ms to draw). **Browser**
9. The accessibility scan (axe) reports no problems in light or dark mode, with a parent open. **Browser**
10. A step whose parent is closed shows on the matrix on its own, marked "under a closed task". **Browser**

**Out of scope.** A drag handle to reorder steps. Steps on the phone (8.1).

**Boundaries.** All existing keyboard shortcuts and the accessibility checks keep passing (the 7.3 principle).

**Dependencies.** ST1. Question B settles test 3.

**Risks.** The matrix's row layout was designed task by task (noted in 7.3). Nesting adds weight, so I'd keep the open state per session and closed by default.

**Size: M.**

### ST4: Close a parent and its steps cleanly (S)

**The job.** When I finish the last step, or close a piece of work early, I want the parent and its steps to end up in a state that's true, so the list stays believable (1.4). We'll know it worked when no done parent is left holding open steps unless I chose that.

**Before and after.** Today closing affects one task. After:

- Completing the last open step shows "All 13 steps done. Complete the parent too?" with **Complete parent** and Undo. Nothing closes by itself.
- Completing or dropping a parent with open steps asks **Close its 3 open steps too?** with Yes, No and Cancel. Yes closes them the same way (done or dropped). Undo reopens all of them.
- Reopening a step under a done parent reopens the parent too, and the toast says so (question D).

**What changes.** `complete`, `drop` and `reopen` in `src/tasks.ts` gain an optional `withSteps` flag and save the parent and steps in one write (`saveMany`, as merge does). The toast and a small confirm in `public/app.js`. The review's done and drop buttons use the same path.

**Test cases.**

1. Completing the last open step offers to complete the parent and doesn't complete it. **Browser**, and **API** (the parent stays open)
2. Completing a parent with `withSteps` closes every open step as done in one save. Already closed steps keep their status and dates. **API**
3. Dropping a parent with `withSteps` drops its open steps. **API**
4. Closing a parent without `withSteps` leaves its steps open, and they show as "under a closed task" (ST3 test 10). **API**
5. Undo after closing a parent and its steps reopens exactly those that were open before. **Browser**
6. Reopening a step whose parent is done reopens the parent. **API**
7. A failed save part way leaves nothing half closed: the parent and steps are written together or not at all. **Unit**
8. Closing a parent from a review card asks the same question. **Browser**
9. A Lunatask step completed by a sync never triggers the "complete the parent?" prompt or closes anything else here (syncs don't act for you). **Unit**

**Out of scope.** Completing a parent automatically. Anything in Lunatask: the "tick it off in Lunatask too" message stays for each Lunatask task closed (D8).

**Boundaries.** Every close stays undoable and nothing is deleted (D18).

**Dependencies.** ST1. Shows best after ST3.

**Risks.** A three-way question (Yes, No, Cancel) is easy to mis-hit. Cancel is the default and Esc picks it.

**Size: S.**

### ST5: Duplicates, the review and merging understand steps (S)

**The job.** When a parent has steps, I want the duplicate box, the review and merging to treat it as one piece of work, so they don't nag me about things that are fine. We'll know it worked when a week of normal use brings no duplicate or idle suggestion caused by a parent and its own steps.

**What changes.**

- `src/duplicates.ts`: never pairs a parent with its own steps, or two steps of the same parent ("Update README" and "Update README badges" in one checklist are meant to be separate).
- `src/priority.ts` and `src/review.ts`: a parent's last attention is the latest of its own and its steps'. Steps following their parent aren't "Not placed yet". Steps get no idle card of their own; overdue and missed cards still apply to steps, since their dates are real.
- `merge` in `src/tasks.ts`: a task with steps can only be the one kept, never the one merged away. A step can be merged with its parent's other steps or with any top-level task.

**Test cases.**

1. A parent and a step with near-identical titles aren't suggested as duplicates. **Unit**
2. Two steps of the same parent with near-identical titles aren't suggested. Two steps under different parents still can be. **Unit**
3. A parent untouched for 40 days with a step edited yesterday isn't idle. **Unit**
4. A step that follows its parent never gets an "unplaced" or "idle" card. **Unit**
5. An overdue step gets an overdue card, which names its parent. **Unit** and **Browser**
6. Merging a task that has steps into another answers 400 with "Move its steps first, or keep this one". **API**
7. Merging a duplicate into a task that has steps works as today, and the kept task's steps are unchanged. **API**
8. The duplicate check stays under 100ms at 2,000 open tasks with 300 of them steps (Q8's limit). **Unit**

**Do now's limit.** A step counts towards the limit only when it shows in Do now in its own right. Steps following their parent don't count, so a 13-step parent counts once.

**Out of scope.** Suggesting that loose tasks could be grouped under a parent.

**Boundaries.** Duplicates are still suggested, never merged automatically (D4).

**Dependencies.** ST1.

**Risks.** Low. These are pure functions with existing tests to extend.

**Size: S.**

### ST6: Capture steps from indented lines, and add a step in the app (M)

**The job.** When a Claude or Gemini conversation ends with a checklist, I want indented lines to arrive as steps under the line above them, so a piece of work arrives as one thing. We'll know it worked when an inbox file with a task and 13 indented steps arrives as one parent with 13 steps.

**Before and after.** Today indentation is thrown away and every line is its own task. After:

```
- GitHub profile review !2 #claude
  - Pin the three best repos
  - [ ] Rewrite the profile README
```

arrives as one parent with two steps. Lines indented further than one level are flattened to steps of the same parent, and the result says so (question E). In the app, **Add step** on an open parent (and `a` on a selected parent) captures a step directly, with the same shortcuts as the capture box.

**What changes.** `parseCaptureLines` in `src/capture.ts` keeps each line's indent before trimming and returns a parent for indented lines. `captureMany` creates parents before their steps, and its dedupe key gains the parent, so the same step title under two parents isn't skipped. A step line's own shortcuts (`!1`, `due:`) apply to the step. The paste box, inbox (`src/sources/inbox.ts`) and the user guide's "Adding tasks" section.

**Test cases.**

1. A task line with two lines indented under it (two spaces, four spaces or a tab) creates one parent and two steps. **Unit**
2. A line indented under a header line (no title) is a top-level task, as today. **Unit**
3. A line indented three levels is a step of the nearest top-level task above it, and the result reports "1 line flattened". **Unit**
4. The same step title under two different parents creates both. Pasting the same block twice creates nothing the second time. **Unit**
5. A step line's `!1` and `due:` apply to that step only. The parent's apply to the parent only. **Unit**
6. Ticked lines (`- [x]`) under a parent are skipped, as today. **Unit**
7. An inbox file saved as UTF-16, with indented lines, arrives the same as UTF-8 (Q4). **Unit**
8. A file that indents its very first line, with no task above, takes every line as top-level and says so. **Unit**
9. Add step: typing "Book venue due:2026-12-20" under a parent creates a step with that due date, shown in the parent's list. **Browser**
10. Hostile input: a 5,000-line pasted block with deep indentation is parsed in under a second, with no more than one level of steps. **Unit**

**Out of scope.** Indented checkboxes in your notes folders (`LOCAL_FOLDERS`): those mirrors stay flat for now, like Lunatask's. Steps of steps.

**Boundaries.** Capture stays deliberate, never scraping (D9). Nothing is sent anywhere.

**Dependencies.** ST1. Can move to the next sprint on its own if the sprint runs long.

**Risks.** This changes what an existing paste does: a block you've pasted before with indented lines would now group them. I'd say so in the user guide and in the capture result the first time it happens.

**Size: M.**

## Sprint view

Six stories, three M and three S, about four days. Every story depends only on ST1, so after ST1 each can be built, reviewed and demoed on its own.

1. **ST1** Data model and API (M). Everything else needs it.
2. **ST2** Move under, and convert the GitHub tasks (S). First after ST1 because it meets the need that started 8.3.
3. **ST3** Progress and opening a parent (M).
4. **ST4** Closing (S).
5. **ST5** Duplicates, review, merging (S).
6. **ST6** Capture from indented lines (M). Last, because it changes what existing pastes do, and the one to move to Sprint 3 if the sprint runs long.

**Backlog 8.3's "done when" is met as written:** a parent with steps can be captured from an inbox file (ST6), shows its progress (ST3) and closes cleanly (ST4), the GitHub tasks are moved under their parent (ST2), and tests cover nesting, closing and older files (ST1, ST4).

**Sprint 3** would then be L1 and L2, refined when the Lunatask spike closes.

## Questions for Rory

Each has my recommendation. Answering "all as recommended" works, as on 26 October.

|  | Question | Recommended | Why |
| --- | --- | --- | --- |
| A | Sprint number | Subtasks are Sprint 2; Lunatask L1 and L2 move to Sprint 3 | L1 and L2 wait on the spike's second run |
| B | A new step's quadrant | Follows its parent until you place it | Moving the parent moves its steps; no 13 placements |
| C | Group Lunatask tasks here? | Yes, as grouping in this app only | Nothing goes to Lunatask (D8); its API has no subtasks |
| D | Reopen a step under a done parent | Reopen the parent too, with Undo | A done parent with open work isn't true |
| E | Lines indented more than one level | Make them steps of the same parent, and say so | Keeps one level without losing any line |
| F | Drag a task onto another to nest it | Not this sprint; Move under in the edit panel | Drag already moves tasks to quadrants and Day slots |
| G | Add browser tests | Yes, Playwright as a dev-only dependency | Display cases become automatic, as in RFI Respond |
| H | Converting the 13 GitHub tasks | I run the script on your PC; you confirm its list | Your time goes on the check, not the clicks |

G means installing Playwright and its browser in the project at build time, which I'd do only with your yes. It adds nothing to what the app needs to run (D1).

### Answers

Given by Rory on 15 December 2026: all as recommended. A to H stand as written in the table above, including G (browser tests with Playwright as a dev-only dependency) and H (I convert the 13 GitHub tasks on your PC once you confirm the list).

## Ready, and what happens next

All six stories have test cases, boundaries checked, dependencies clear and no spike behind them. They **are Ready, Sprint 2: you agreed the test cases and answered A to H on 15 December**.

After your sign-off, and with your yes to each:

1. Done 15 December: your answers recorded here, the 8.3 status in `BACKLOG.md`, and the Sprint 1 refinement's note that L1 and L2 move to Sprint 3.
2. Done 15 December: the task app's status record (`docs/status.json`) for the Project Overview.
3. Building starts only when you say go: the agreed test cases first, then the code, then an independent review and the demo.
