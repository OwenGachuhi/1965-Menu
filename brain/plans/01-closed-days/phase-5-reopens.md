# Phase 5: "Reopens {day}" line

Back to [[plans/01-closed-days/overview]]

## Goal

On a closed day, tell students when the cafeteria opens next ("Reopens Monday, Jan 5 at 8:00 AM"), which is the question they have after seeing "Closed today".

## Changes

- `app.js`: add the pure function `nextOpenDate(fromDate, hours)`. It steps forward one day at a time using `dayStatus` and stops after a fixed limit (about 60 days, so a long break or an empty `open_days` can never loop forever). It returns `null` if no open day is found within the limit.
- `renderStatusBanner`: on a closed day, show "Reopens {weekday, Mon D} at {breakfast_start}" next to the reason, or nothing when the result is `null`. Show the date only when it is more than six days away, otherwise "Reopens Monday" is enough. Use `toLocaleDateString` with the visitor's locale, as the time display already does.
- Optional, decide while implementing: after hours on an open day, the regular `closed` state could also say "Opens tomorrow at 8:00 AM" or "Reopens Monday…". It is the same function, so it costs little, but leave it out if it clutters the banner.

## Data structures

- `nextOpenDate(from: Date, hours) → Date | null`.

## Verification

- Static: `node --check app.js`.
- Runtime with `?now=`: Saturday → Monday. Friday after a closure ending Monday → Tuesday. Inside a two-week break → the date shown. `open_days: []` loaded directly in `menu.json` → no "Reopens" line and no hang.
