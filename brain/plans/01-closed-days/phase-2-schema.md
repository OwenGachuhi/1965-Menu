# Phase 2: Normalize `open_days` and `closures`

Back to [[plans/01-closed-days/overview]]

## Goal

`normalizeMenu` always produces valid `hours.open_days` and `hours.closures`, whatever the file contains, so that later code can trust them.

## Changes

- `app.js` `normalizeMenu` (where the `hours` defaults are set):
  - `open_days`: if it is an array, lowercase the codes, keep only the seven known codes, remove duplicates, and sort them Monday to Sunday. If it is missing or not an array, use all seven days. An array that is present but empty stays empty: the dashboard validation (phase 6) stops a manager from publishing that.
  - `closures`: keep entries whose `start` is a real calendar date (`YYYY-MM-DD` and round-trips through `Date`). Clear an `end` that is invalid or before `start`. Trim `label` and default it to `''`. Sort by `start`.
- Add small date helpers next to `toMinutes`: `isIsoDate(str)`, and `localDateKey(date)`, which returns `YYYY-MM-DD` built from local `getFullYear/getMonth/getDate`. **Do not use `toISOString()`**: it returns the UTC date, which is off by one day in the evening in US time zones.
- `menu.json`: add `"open_days": ["mon","tue","wed","thu","fri"]` and `"closures": []` to `hours`. Mon–Fri is confirmed (closed on weekends). Leave `closures` empty: no real holiday dates are known yet.
- `buildOutput`: write `open_days` and `closures` in their normalized form, so a publish never brings back bad entries.

## Data structures

- `WEEKDAYS = ['sun','mon','tue','wed','thu','fri','sat']`: indexed by `Date#getDay()`.
- `Closure = { start: 'YYYY-MM-DD', end?: 'YYYY-MM-DD', label: string }`.

## Verification

- Static: `node --check app.js`, and `menu.json` parses.
- Runtime (browser console after load, `state` is not global, so temporarily log or check through the dashboard download):
  - A `menu.json` with no `open_days` or `closures` loads with all seven days and `[]`, and the badge behaves as before.
  - `open_days: ["MON","fri","xyz","fri"]` becomes `["mon","fri"]`.
  - Closures with `start: "2026-13-40"`, a missing start, or `end` before `start` are dropped or become a single day, as described above.
  - **Download menu.json** in the dashboard and check that the output contains the normalized fields.
