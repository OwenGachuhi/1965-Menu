# Phase 2: Normalize `open_days` and `closures`

Back to [[plans/01-closed-days/overview]]

## Goal

`normalizeMenu` always produces valid `hours.open_days` and `hours.closures`, whatever the file contains, so that later code can trust them.

## Changes

- `app.js` `normalizeMenu` (where the `hours` defaults are set):
  - `open_days`: if it is an array, lowercase the codes, keep only the seven known codes, remove duplicates, and sort them Monday to Sunday. If it is missing or not an array, use all seven days. If it is an array that is empty after cleaning, use `FALLBACK_OPEN_DAYS` (Mon–Fri). Put the rule in one helper, `openDaysOf(hours)`, that both `normalizeMenu` and `dayStatus` (phase 3) call, so the fallback lives in one place.
  - `closures`: if not an array, use `[]`. Skip non-object entries. Keep entries whose `start` passes `isIsoDate`. **Delete** (not blank) an `end` that is missing, empty, invalid, or before `start`, so a one-day closure is stored as `{ start, label }`. Trim `label` (`String(label ?? '')`). Sort by `start`. Drop any other keys.
- Add small date helpers next to `toMinutes`, following the "Date handling rules" in the overview:
  - `parseIsoDate(str) → Date | null`: regex `^(\d{4})-(\d{2})-(\d{2})$`, build `new Date(y, m - 1, d)` (local), return `null` unless the parts round-trip. **Never `new Date('YYYY-MM-DD')`**: that is UTC midnight, the previous day in US time zones.
  - `isIsoDate(str) = parseIsoDate(str) !== null`.
  - `localDateKey(date)`: `YYYY-MM-DD` from local `getFullYear/getMonth/getDate`. **Never `toISOString()`**.
  - Keep the closure-cleaning logic in one function (`normalizeClosures(list)`), because phase 2 uses it on load and in `buildOutput`, and phase 3 relies on the same rules for live dashboard edits.
- `menu.json`: add `"open_days": ["mon","tue","wed","thu","fri"]` and `"closures": []` to `hours`. Mon–Fri is confirmed (closed on weekends). Leave `closures` empty: no real holiday dates are known yet.
- `buildOutput`: write `out.hours.open_days` and `out.hours.closures` through the same normalizers, so a publish never brings back bad entries or an empty `end: ""` from the date input. (`validateMenu` in phases 6–7 blocks the cases a manager should fix; normalization only cleans.)
- No status logic reads the new fields yet, so this phase changes nothing on the student page, even with Mon–Fri in `menu.json`.

## Data structures

- `WEEKDAYS = ['sun','mon','tue','wed','thu','fri','sat']`: indexed by `Date#getDay()`.
- `FALLBACK_OPEN_DAYS = ['mon','tue','wed','thu','fri']`: used when `open_days` is present but empty.
- `Closure = { start: 'YYYY-MM-DD', end?: 'YYYY-MM-DD', label: string }`.

## Verification

- Static: `node --check app.js`, and `menu.json` parses.
- Runtime (browser console after load, `state` is not global, so temporarily log or check through the dashboard download):
  - A `menu.json` with no `open_days` or `closures` loads with all seven days and `[]`, and the badge behaves as before.
  - `open_days: ["MON","fri","xyz","fri"]` becomes `["mon","fri"]`.
  - `open_days: []` and `open_days: ["xyz"]` become Mon–Fri.
  - Closures with `start: "2026-13-40"`, `start: "2026-02-30"` or a missing start are dropped. `end` before `start`, `end: ""` and `end: "nope"` become a single day with no `end` key.
  - `closures: "x"` and `hours` missing entirely load without errors.
  - Set the computer's time zone to America/Los_Angeles (or any UTC−), and check `localDateKey(parseIsoDate('2026-12-24'))` is `2026-12-24`. This is the off-by-one guard.
  - Opening the dashboard right after load shows "All changes published" (no false dirty state).
  - **Download menu.json** in the dashboard and check that the output contains the normalized fields.
