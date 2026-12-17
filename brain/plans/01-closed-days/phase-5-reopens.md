# Phase 5: "Reopens {day}" line

Back to [[plans/01-closed-days/overview]]

## Goal

On a closed day, tell students when the cafeteria opens next ("Reopens Monday, Jan 5 at 8:00 AM"), which is the question they have after seeing "Closed today".

## Changes

- `app.js`: add the pure function `nextOpenDate(fromDate, hours)`. It starts from the **day after** `fromDate`, on a copy set to local noon (`new Date(y, m, d + 1, 12)`, so DST shifts can never move it across midnight), and steps with `setDate(getDate() + 1)`, never by adding milliseconds. It checks each day with `dayStatus` and stops after 400 days (a summer closure can run three months, so a 60-day cap would wrongly hide the line; 400 iterations is trivial and always ends). It returns `null` if no open day is found.
- Empty `open_days` needs no special case here: `dayStatus` already falls back to Mon–Fri (phases 2–3), so the next open day is the following weekday that is not a closure.
- `renderStatusBanner`: on a closed day, show "Reopens tomorrow at 8:00 AM" when the next open day is tomorrow, "Reopens Monday at 8:00 AM" within six days, and "Reopens Monday, Jan 5 at 8:00 AM" when further away; nothing when the result is `null`. The time is the earliest of `breakfast_start` and `espresso_open` formatted with `fmtTime`. Use `toLocaleDateString` with the visitor's locale, as the time display already does. "Tomorrow" is decided by comparing `localDateKey`s, not by subtracting timestamps.
- Optional, decide while implementing: after hours on an open day, the regular `closed` state could also say "Opens tomorrow at 8:00 AM" or "Reopens Monday…". It is the same function, so it costs little, but leave it out if it clutters the banner.

## Data structures

- `nextOpenDate(from: Date, hours) → Date | null`.

## Verification

- Static: `node --check app.js`.
- Runtime with `?now=`: Thursday Staff Day → "Reopens tomorrow". Saturday → Monday. Friday after a closure ending Monday → Tuesday. Inside a two-week break → the date shown. A temporary closure from 2027-05-15 to 2027-08-31 at `?now=2027-06-01T10:00` → "Reopens Wednesday, Sep 1". `open_days: []` loaded directly in `menu.json` → behaves like Mon–Fri: Saturday → "Reopens Monday". The `null` case (no line) is now only reached if closures cover 400 days in a row.
- Across DST: `?now=2027-03-13T10:00` (Saturday before US spring-forward) → "Reopens Monday", not Sunday or Tuesday.
