# Phase 3: Day-status function wired into the status logic

Back to [[plans/01-closed-days/overview]]

## Goal

One pure function decides whether a given day is open. Every serving check runs it first. This is the actual bug fix.

## Changes

- `app.js` "Time-of-day status" block:
  - Add `dayStatus(date, hours)`. It is pure, takes the hours explicitly and does not read `state`. It returns `{ open: true }`, `{ open: false, reason: 'closure', label }` (a closure covers the date; closures are checked first, and the first match wins) or `{ open: false, reason: 'weekday' }` (the weekday is not in `open_days`). Closure matching compares `key = localDateKey(date)` as `start <= key && key <= (validEnd || start)`. String comparison is enough because the format is fixed-width.
  - **Robust to live edits:** while the dashboard is open, `markChanged()` re-renders the student page from `state.menu` before any normalization, so `dayStatus` must skip closures whose `start` fails `isIsoDate` and treat an empty/invalid/earlier `end` as `start`. Use `end || start` semantics, **not** `end ?? start` (an empty date input writes `''`, which `??` keeps, and the closure would never match). Read the weekdays through `openDaysOf(hours)` (phase 2): not an array → all days, empty → Mon–Fri. This also covers a manager unticking every box in the dashboard mid-edit.
  - **Thread the date, not just minutes.** Today `mainServing(m)` and `espressoServing(m)` take minutes and `getStatus(now)` passes minutes down, so a helper cannot see which day it is. Change the helpers to take a `Date` (`now = pageNow()`) and derive minutes inside. Add one shared guard, `const openToday = (now) => dayStatus(now, state.menu.hours).open`, and have `mainServing`, `espressoServing`, `currentMeal` and `isStationServing` return `false`/`null` when it is false. `getStatus(now)` checks `dayStatus` first and returns `'closed_today'`; otherwise it keeps today's time logic. Every caller passes the same `now`, so badge, cards and pills can never disagree within one render.
  - `timeKey` takes one `now = pageNow()` and includes `localDateKey(now)`, so the page re-renders when midnight passes (for example from Friday night into Saturday) even if the time-of-day status has not changed. `renderStatusBanner` stores `timeKey(now)` with the same `now` it renders with.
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
  - A file with `open_days: []`: Wednesday 10:00 → Open, Saturday 10:00 → Closed today (Mon–Fri fallback).
  - Midnight rollover: open `?now=2026-12-18T23:59` (Friday, clock keeps running from phase 1), wait about 90 seconds: the page switches to the closed-today badge on its own, without a reload.
  - Live edit: in the dashboard, add a closure and clear its start field, then clear its end field. The student page behind the dialog keeps rendering and the console shows no errors.
