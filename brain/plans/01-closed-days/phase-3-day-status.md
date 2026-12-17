# Phase 3: Day-status function wired into the status logic

Back to [[plans/01-closed-days/overview]]

## Goal

One pure function decides whether a given day is open. Every serving check runs it first. This is the actual bug fix.

## Changes

- `app.js` "Time-of-day status" block:
  - Add `dayStatus(date, hours)`. It is pure, takes the hours explicitly and does not read `state`. It returns `{ open: true }`, `{ open: false, reason: 'closure', label }` (a closure covers the date; closures are checked first, and the first match wins) or `{ open: false, reason: 'weekday' }` (the weekday is not in `open_days`). Closure matching compares `localDateKey(date)` strings between `start` and `end ?? start`. String comparison is enough because the format is fixed-width.
  - `getStatus` returns a new status, `'closed_today'`, when the day is closed. Otherwise it keeps today's logic unchanged.
  - `mainServing`, `espressoServing`, `currentMeal` and `isStationServing` return false or null on a closed day. Do this with a single day check they all share, not a separate check in each one.
  - `timeKey` includes `localDateKey(pageNow())`, so the page re-renders when midnight passes (for example from Friday night into Saturday) even if the time-of-day status has not changed.
- Add a `STATUS.closed_today` entry (red, like `closed`) for now. Phase 4 refines the label and the reason text.

## Data structures

- `DayStatus = { open: true } | { open: false, reason: 'closure' | 'weekday', label?: string }`.

## Verification

- Static: `node --check app.js`.
- Runtime with `?now=` (see the matrix in [[plans/01-closed-days/testing]]):
  - Saturday 10:00 → closed-today badge. Every station shows "Not serving". No schedule card is marked "Now".
  - Wednesday 10:00 → Open, exactly as before.
  - A temporary closure covering today in `menu.json` → closed on Wednesday at 10:00. The first day, the last day and the day after the range give closed, closed and open.
  - A file with no `open_days` and a Saturday at 10:00 → Open (backward compatibility).
  - Midnight rollover: open the page at `?now=` Friday 23:59 and confirm `timeKey` changes for Saturday 00:00. Check this by calling the function with a fixed date; a real rollover cannot be simulated.
