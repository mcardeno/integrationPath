# Integration Path (Rev 1.24)

Lab installation status in one web page: a weekly To do, an Install schedule (Gantt chart of what is left to install, with completed work in green), a Dashboard that leads with Priorities at a glance (what isn't installed yet: late, due soon, later) and Status at a glance (S-curves and scorecards that drill down to every cable, or a Lab map of how the whole lab is interconnected), Data Alignment actions that stop installation being proven, for each file owner, a Microsoft Project catch-up (Excel or XML), higher assembly / SWBS definitions and PowerPoint decks made from the live numbers.

**Privacy:** everything runs in this page. Your data stays in your own Excel files; nothing is uploaded or sent. The browser remembers only file locations and settings.

## Use
1. Open the page in **Edge or Chrome**.
2. **Owner:** the app opens on Start new or Continue with my history file → Start new → download the definitions template, connect the definitions workbook, equipment list (optional Location column: compared with the Project key in the lab cross-check; optional Part number column for the installation duration report) and cable list (several tabs are fine: tick the ones to read) — any one to start, then create the history file in your OneDrive/SharePoint folder. Link the Microsoft Project export (Excel or XML) in Schedule Update. What is tracked (scope) comes from the export itself (Rev 1.23): set up its Phase, Subtask, Applicable Tag and Monitor columns in the column setup, then say once in Schedule Update → Subtask words what each Subtask word means (Requested, Received, Installed, or Tracked from Project only). Only tasks with Monitor = Yes are tracked; Applicable Tag NA means a task with no tag, tracked from Project alone. Without those columns, a **Project key** tab in the definitions workbook (Project Unique ID, Tag, Step) does the same job, as before. Optional Baseline Start, Baseline Finish and Baseline Work columns add a baseline line to the S-curves (hidden until Show baseline is ticked).
3. **Viewers:** give them the **viewer app** link only (the `viewer` repo). It has no owner option at all: they pick the owner's history file and everything is read-only. Keep the history file in its own OneDrive folder where only the owner can edit.
4. Later visits: one "Allow access and open" click.
5. Owner → Settings → **Download functionality checklist** to test every feature.

## Files
- `index.html` — the whole app (owner and viewer).
- The viewer app is published from its own repo (`index.html` built from the same source, same revision).
- `brief.md` — decisions and revision history.
