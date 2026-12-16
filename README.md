# Integration Path (Rev 1.20)

Lab installation status in one web page: a weekly To do, a Dashboard that leads with Priorities at a glance (what isn't installed yet: late, due soon, later) and Status at a glance (S-curves and scorecards that drill down to every cable, or a Lab map of how the whole lab is interconnected), Data Alignment actions that stop installation being proven, for each file owner, a Microsoft Project catch-up (Excel or XML), higher assembly / SWBS definitions and PowerPoint decks made from the live numbers.

**Privacy:** everything runs in this page. Your data stays in your own Excel files; nothing is uploaded or sent. The browser remembers only file locations and settings.

## Use
1. Open the page in **Edge or Chrome**.
2. **Owner:** the app opens on Start new or Continue with my history file → Start new → download the definitions template, connect the definitions workbook, equipment list (optional Location column: compared with the Project key in the lab cross-check; optional Part number column for the installation duration report) and cable list (several tabs are fine: tick the ones to read) — any one to start, then create the history file in your OneDrive/SharePoint folder. Link the Microsoft Project export (Excel or XML) in Schedule Update. Add a **Project key** tab to the definitions workbook (Project Unique ID, Tag, Step): it sets what is tracked (scope), matches tasks by Unique ID and gives the requested, received and installed S-curves.
3. **Viewers:** give them the **viewer app** link only (the `viewer` repo). It has no owner option at all: they pick the owner's history file and everything is read-only. Keep the history file in its own OneDrive folder where only the owner can edit.
4. Later visits: one "Allow access and open" click.
5. Owner → Settings → **Download functionality checklist** to test every feature.

## Files
- `index.html` — the whole app (owner and viewer).
- The viewer app is published from its own repo (`index.html` built from the same source, same revision).
- `brief.md` — decisions and revision history.
