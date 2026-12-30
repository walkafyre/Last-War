# LW Command Post — Change Log

All notable changes to the personal Last War: Survival command tools are recorded here.
Packages are named `lw-command-post-YYYY-MM-DD-HHMM.zip`.

## 2026-12-29 — Fix tabs not appearing
- Fixed a JavaScript syntax error in the Alliance Roster form that prevented the rest of the script (including tab rendering) from running.
- Tabs should now appear normally again.

## 2026-12-29 — Alliance Roster Database (ARD) on R4/5
- Added collapsible **Alliance Stats** box under the R4/5 tab.
- Alliance Roster Database supports up to 100 members with fields: Name, Total Power, Total Hero Power, Squad 1–4 Strength, HQ Level, Rank, Notes, Last Train Date, and Previous Train Dates (multiple).
- Users can add custom fields, sort by any visible column, and page through members (10 at a time).
- Manual add/edit/delete, CSV upload, and downloadable template CSV.
- Data is saved with the rest of the app (localStorage / full backup).

## 2026-12-29 — Touch support for primary tab ordering
- Drag-and-drop reordering of primary tabs now works on mobile/touch devices (in addition to mouse).
- Touch and hold, then drag to reorder. The top 4 items still become the visible tabs.

## 2026-12-29 — Drag-and-drop primary tabs (collapsible)
- Primary Tabs section on Settings is now collapsible.
- Replaced checkboxes with a drag-and-drop list. The top 4 items in the ordered list become the visible tabs (in that order). The rest go to the ⋯ menu.
- Order is saved. New tabs automatically appear at the bottom of the list.

## 2026-12-29 — Configurable primary tabs + R4/5 & Settings
- Added two new tabs: **R4/5** (placeholder) and **Settings**.
- On the Settings tab, choose up to 4 tabs to keep on the top bar. The rest appear in the ⋯ menu.
- Preference is saved and restored. Any future tabs will automatically appear in the Settings list.
- Default primary tabs remain Time, Power, Help, Train.

## 2026-12-29 — Compact tab bar with More menu
- Tab bar now shows 4 primary tabs (Time, Power, Help, Train).
- A “⋯” menu button on the right opens a dropdown with the remaining tabs (Hedge, Buffs).
- Clicking outside the menu closes it. Active state is shared between primary tabs and menu items.

## 2026-12-28 19:24 — Spreadsheet upload option
- Added ability to upload a CSV file as an alternative to the Google Sheet link on the Train History tab.
- Uploaded CSV uses the same column detection (Date / Last Train / etc. and Name / Conductor) and replaces the current history.
- Note in UI: Excel files should be saved as CSV first.

## 2026-12-28 19:21 — Broader date column matching
- Date column detection now also matches headers like “Last Train”, “Train Date”, or “Last Run” (in addition to Date / Time / Day / When).

## 2026-12-28 19:07 — Train tab
- Added new Train tab with two sub-tabs:
  - **Train History**: Enter a Google Spreadsheet URL (or refresh from the last saved link). Pulls names and dates, sorts most recent first, shows up to 20 rows with a “Show More” option. Sheet must be shared as “Anyone with the link can view.”
  - **Schedule Conductors**: Placeholder (empty for now).
- Sheet URL and last loaded history are saved with the rest of the app data (localStorage).

## 2026-12-28 17:22 — Coop Buffs in one box (restored base)
- Restored from the user-uploaded previous version of the app.
- Placed Coop Buff I (+20%) and Coop Buff II (+45%) toggles inside a single shared box.
- Turning one on still automatically turns the other off (mutually exclusive).

## 2026-12-28 17:11 — Coop Buff I / II split (rebuild)
- Split the single Alliance Coop Buff into two exclusive toggles:
  - Coop Buff I: +20% speed
  - Coop Buff II: +45% speed
  - Only one (or neither) can be active at a time.
- (Note: This was a full rebuild after the conversation moved to a new project workspace; later replaced by the restored version above.)

## Earlier features (accumulated before project move)
- Time calculator with Capitol Position toggles (Secretary of Development, Secretary of Science, Vice President) using in-game buff amounts.
- Free speed-up time stored as hours/minutes/seconds and applied to calculations.
- Power log with date and notes.
- Help Time tab with Lawyer survivors (UR/SSR with gold/purple styling), hub base helps/slots/extra time, and combinatorial optimizer for best arrangement.
- Lawyers sorted: gold (UR) first, then purple (SSR), each group by help time descending.
- Full JSON backup/export and import.
- Clear-on-focus for number inputs (shows 0 by default, blanks on tap).
- Alliance Coop Buff as a real toggle switch (later split into I/II).
- PWA support (manifest, service worker, icons) for adding to home screen.
- Cpt Hedge dashboard embedded as an iframe tab.
- Single-file offline-friendly design with localStorage persistence.
- “Tech” label used instead of “Res” for research-related capitol options.
