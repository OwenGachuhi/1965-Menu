# Phase 1: One page clock with a `?now=` override

Back to [[plans/01-closed-days/overview]]

## Goal

Every time-dependent function reads "now" from a single source, and that source can be set from the URL. This is scaffolding: every later phase is checked by loading a date and time that would otherwise mean waiting for a weekend or a holiday.

## Changes

- `app.js` (the "Time-of-day status" block): add `pageNow()`. It returns `new Date()`, or, when a valid `?now=YYYY-MM-DDTHH:MM` query parameter was given, `new Date(Date.now() + clockOffsetMs)`. The offset is computed once at startup as `overrideDate - Date.now()`, so the preview clock **keeps running** from the given time and the 30-second `tick` sees minutes and midnight pass (this is what makes the rollover test in phase 3 runnable).
- Parse the parameter with a regex and build `new Date(y, m - 1, d, hh, mm)` (local time), checking the parts round-trip (see "Date handling rules" in the overview). Do not hand it to `new Date(string)`: browsers differ on strings without an offset. An invalid value is ignored (`clockOffsetMs = 0`) with a `console.warn`, not an error.
- Change `nowMinutes`, `getStatus`, `currentMeal`, `isStationServing`, `updateStatusTime` and `timeKey` (their `new Date()` defaults included) to use `pageNow()`. Do not change `last_updated`, `buildOutput`, the publish commit message, or the default date for a new closure (phase 7): those are real wall-clock times.
- When the override is active, the "As of …" text shows the preview date and time and a visible "(preview)" marker, so a shared preview link is never mistaken for live status.

## Data structures

- `clockOffsetMs: number` (0 when there is no override), set once before the first render in `init`.

## Verification

- Static: `node --check app.js`.
- Runtime: `?now=2026-12-16T09:00` shows Open and the Breakfast card marked "Now". `?now=2026-12-16T16:00` shows Afternoon. `?now=2026-12-16T20:00` shows Closed. `?now=2026-12-16T14:59`, wait about a minute: the page re-renders to Afternoon on its own (clock advances). With no parameter, the page matches the real time. `?now=garbage` and `?now=2026-02-30T10:00` fall back to the real time with a console warning and no errors.
