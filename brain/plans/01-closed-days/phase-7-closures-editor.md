# Phase 7: Dashboard closures editor

Back to [[plans/01-closed-days/overview]]

## Goal

A manager can add, edit and remove closed dates and breaks in Hours & Settings.

## Changes

- `app.js` `renderSettingsPanel`: add a new "Closed Dates & Breaks" card below the hours card. Each closure has a row with a label (text), a first day closed (`type="date"`), a last day closed (`type="date"`, optional, with the hint "Leave blank for a single day") and a Remove button. Under the rows sits an "Add closed date" button. Show the list sorted, and mark closures whose end date has passed as "Ended" so they can be removed. Do not delete them automatically, so no data is lost unexpectedly.
- `onManagerInput`: add a `closure` scope that writes `hours.closures[i][field]`, following the pattern the `announcement` scope already uses.
- `onManagerClick`: add `add-closure` (pushes `{ start: localDateKey(new Date()), label: '' }`, the real date, not `pageNow()` and not `toISOString()`, then re-renders and focuses the new row's label) and `remove-closure` actions.
- The `closure` scope writes the raw input value. An emptied end date writes `''`; that is fine because `dayStatus` (phase 3) uses `end || start` and `buildOutput` (phase 2) deletes empty `end` keys.
- `validateMenu`: each closure needs a valid start date, and an end date, when set, must not be before the start. Error messages name the closure by its label or its date.
- Sorting happens in normalization (phase 2) when the file is loaded and in `buildOutput`. Do not re-sort while the manager is typing, or rows would jump around under the cursor.

## Data structures

None new. This phase edits `Closure[]`.

## Verification

- Static: `node --check app.js`.
- Runtime: add "Winter Break" from today until next week → download, and the JSON shows the closure. Then load the student view with today's date (after saving the downloaded file locally) → "Closed today • Winter Break". An end date before the start blocks publishing with a clear message. Remove works. Discard restores. On a phone-width viewport the date inputs are usable (they open the native date picker), and a screenshot shows the layout does not overflow.
