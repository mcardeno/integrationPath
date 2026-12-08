# Integration Path — brief

Lab installation status for the lab integration work: equipment status, cable progress, flags where the lists disagree, a Microsoft Project catch-up, and definitions of higher assemblies and SWBS.

## Category
Productivity app that handles work data (Mark's Build Standards: Productivity apps + Work and company data).

## Decisions (Rev 1)
- One self-contained index.html, no libraries, no network calls, system fonts only. Edge or Chrome (File System Access). Nothing uploaded; the browser keeps only file locations and settings.
- Live files (owner): definitions workbook (from the app's template, kept by the owner), equipment list and cable list (kept by their owners, read only). The Project export is loaded only in Schedule Update and saved into the history so viewers get the plan.
- History file (Excel on SharePoint, written only by the owner on every open): Log of every change/sync/swap/override/owner change/note/backup, plus the latest state so viewers need nothing else. Each source's first sync is a dated start list, not a change.
- Column setup: the app guesses, the owner confirms once; status words mapped once; new words and changed headers are asked about, never guessed; cable status once per cable or once per end. All saved as settings in the history.
- Rules of credit: requested 0%; received 20% (setting) + 80% × cables done share; installed (powered up) or all cables done = 100%. Quiet notes: "All cables done, ready for power-up"; "Powered up, N cables still open".
- Dates: Microsoft Project is the source of truth. Where status leads Project, the app proposes a date (day first seen in the history, or the first sync), marked TBC. Project dates that fail the logic are flagged red; the app never changes Project's dates.
- Flags (red): cable done on equipment not received; cable end not in the equipment list; Project ahead of status; Project date fails the logic; Project task with no tag. Owner can change a flag's owner (default: SWBS engineer) and override it with a reason (yellow, numbers use the override). A flag goes only when the tables are corrected (logged as resolved).
- Roles: owner (all tabs) or viewer (history file only; Dashboard plus the tabs the owner ticks; never Schedule Update or Definitions).
- Dashboard: segment scorecards that drill down to SWBS, tags and open cables; S-curve and burn-down of equipment installed (plan from Project, actual with TBC points hollow). Rev 1 has no cable charts.
- Safeguards: missing file → nothing written for it, Find file; very different file → shown and confirmed before syncing; history save failure → Retry.
- Backups: dated copy to a chosen folder, daily/weekly/monthly, keep 1–52 (default weekly, 12).
- Every number shows count and percentage. Labels show "number - description" (Integration Path only).
- Guideline: supplement, don't repeat (judgment, not a hard rule).
- Tested with made-up data only.

## Revision history
- Rev 0: first release. Interfaces tab (System A / System B → higher assemblies per row, row order kept). SWBS format fixes after first real use.
- Rev 0.1: Interfaces tab replaced by Lookup tab (any number of SWBS → one combined list, one per row, plus comma-separated last cell). Brought in line with Mark's Build Standards: system fonts instead of Google Fonts (no outside requests), on-screen privacy line, "What can this do?" panel and hover hints, brief.md added.

- Rev 1: rebuilt as the foundation app: owner/viewer setup, live files with column setup, history file, sync, flags with owner and override, dashboard scorecards with drill-down, S-curve and burn-down, This Week, Lab Status, Schedule Update (Project catch-up), Definitions, backups, functionality checklist. Replaces the Rev 0 Lookup workbook flow (Definitions covers it).
- Rev 1.05: fixes from Mark's Rev 1 testing. Every list sorted by number; every number shown as "number - description" ("(no description)" when missing); tags match across files regardless of spaces, letter case and number-vs-text (440 = 440.00); definitions tabs read by header name, with warnings for likely entry slips (SWBS numbers in the rack column, rack tags found nowhere); equipment list Location column with a Locations counted switch on the Dashboard and Lab Status (new locations asked, never counted until ticked); cable list with several tabs, columns set per tab (matching tabs fill in by themselves), Pulled and Terminated from / to, any date read as one value, new tabs asked about. History file adds Location, Pulled and Tab columns (older history files still open).
- Rev 1.055: optional "SWBS scope" tab in the definitions workbook (SWBS, In scope). A SWBS marked no drops out completely: its tags leave every count and screen, and no flags are raised about them, including cables ending on tags missing from the equipment list (SWBS read from the tag number). A SWBS not listed stays in scope. Cables from in-scope tags to out-of-scope ones still count for the in-scope tag. Settings shows SWBS, tags and flags left out; the history file keeps the scope (Def SWBS scope tab); the template gains the tab.
- Rev 1.06: SWBS scope moved into the app. Settings → SWBS scope lists every SWBS found (SWBS tab, Tags, Racks and consoles, equipment list, both ends of every cable) with where it was found and tags/cables covered, grouped by segment, with segment ticks, tick all/untick all and search; warns when a list isn't linked. Unticked SWBS drop out of counts and flags as in 1.055. New SWBS start ticked with a "new" label and a note in Settings until reviewed. Ticks saved in the history file (settings) and logged; a 1.055 workbook tab is imported once as the starting ticks. Template back to four tabs.
- Rev 1.07: tags left out on purpose (status mapped to "Not tracked", an unticked Equipment scope value, or an unticked SWBS) count as out of scope, never as "not in the equipment list"; a tag truly missing is still flagged. The definitions workbook drops the Tags tab: tag names and SWBS come only from the equipment list (an old Tags tab is ignored, Settings says it can be deleted; rack tags are checked against the equipment list once it is linked). Renamed: column setup "Location" → "Scope filter"; Dashboard/Lab Status "Locations counted" → "Equipment scope".

## Ideas parked
- More capabilities to come (not decided). Add each as a line in the "What can this do?" panel.
