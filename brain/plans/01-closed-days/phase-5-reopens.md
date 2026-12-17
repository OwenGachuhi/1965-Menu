# Phase 5: "Reopens {day}" line

Back to [[plans/01-closed-days/overview]]

## Goal

On a closed day, tell students when the cafeteria opens next ("Reopens Monday, Jan 5 at 8:00 AM"), which is the question they have after seeing "Closed today".

## Changes

- `app.js`: add the pure function `nextOpenDate(fromDate, hours)`. It starts from the **day after** `fromDate`, on a copy set to local noon (`new Date(y, m, d + 1, 12)`, so DST shifts can never move it across midnight), and steps with `setDate(getDate() + 1)`, never by adding milliseconds. It checks each day with `dayStatus` and stops after 400 days (a summer closure can run three months, so a 60-day cap would wrongly hide the line; 400 iterations is trivial, and an empty `open_days` still ends). It returns `null` if no open day is found.
- **Empty `open_days`** (only possible by editing the file by hand; the dashboard blocks it): the badge still says "Closed today", but `nextOpenDate` searches as if `open_days` were Mon–Fri, still skipping closures. So the line shows the following weekday (for example "Reopens tomorrow" on a Wednesday, "Reopens Monday" on a Saturday). Students are never left without a date. Put the fallback in a named constant (`FALLBACK_OPEN_DAYS = ['mon','tue','wed','thu','fri']`) inside `nextOpenDate` only. `dayStatus` and the badge do not use it.
- `renderStatusBanner`: on a closed day, show "Reopens tomorrow at 8:00 AM" when the next open day is tomorrow, "Reopens Monday at 8:00 AM" within six days, and "Reopens Monday, Jan 5 at 8:00 AM" when further away; nothing when the result is `null`. The time is the earliest of `breakfast_start` and `espresso_open` formatted with `fmtTime`. Use `toLocaleDateString` with the visitor's locale, as the time display already does. "Tomorrow" is decided by comparing `localDateKey`s, not by subtracting timestamps.
- Optional, decide while implementing: after hours on an open day, the regular `closed` state could also say "Opens tomorrow at 8:00 AM" or "Reopens Monday…". It is the same function, so it costs little, but leave it out if it clutters the banner.

## Data structures

- `nextOpenDate(from: Date, hours) → Date | null`.

## Verification

- Static: `node --check app.js`.
- Runtime with `?now=`: Thursday Staff Day → "Reopens tomorrow". Saturday → Monday. Friday after a closure ending Monday → Tuesday. Inside a two-week break → the date shown. A temporary closure from 2027-05-15 to 2027-08-31 at `?now=2027-06-01T10:00` → "Reopens Wednesday, Sep 1". `open_days: []` loaded directly in `menu.json` → "Closed today" with the following weekday as the reopen date (Saturday → "Reopens Monday", Wednesday → "Reopens tomorrow", Friday 2026-12-18 with the Winter Break fixture irrelevant → "Reopens Monday"), and no hang. The `null` case (no line) is now only reached if closures cover 400 days in a row.
- Across DST: `?now=2027-03-13T10:00` (Saturday before US spring-forward) → "Reopens Monday", not Sunday or Tuesday.
