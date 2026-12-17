# Phase 1: One page clock with a `?now=` override

Back to [[plans/01-closed-days/overview]]

## Goal

Every time-dependent function reads "now" from a single source, and that source can be set from the URL. This is scaffolding: every later phase is checked by loading a date and time that would otherwise mean waiting for a weekend or a holiday.

## Changes

- `app.js` (the "Time-of-day status" block): add `pageNow()`. It returns `new Date()`, or the date and time from a `?now=YYYY-MM-DDTHH:MM` query parameter, read as local time. The parameter is parsed once at startup. An invalid value is ignored.
- Change `nowMinutes`, `getStatus`, `currentMeal`, `isStationServing`, `updateStatusTime` and `timeKey` to use `pageNow()` instead of calling `new Date()` themselves. Do not change `last_updated` or publish timestamps: those are real wall-clock times.
- When the override is active, the "As of …" text shows the preview date and time and a visible "(preview)" marker, so a shared preview link is never mistaken for live status.

## Data structures

- `clockOverride: Date | null`, set once in `init`.

## Verification

- Static: `node --check app.js`.
- Runtime: `?now=2026-12-16T09:00` shows Open and the Breakfast card marked "Now". `?now=2026-12-16T16:00` shows Afternoon. `?now=2026-12-16T20:00` shows Closed. With no parameter, the page matches the real time. `?now=garbage` falls back to the real time and the console shows no errors.
