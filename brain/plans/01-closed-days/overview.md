# Plan 01: Open days and closed dates

Backlog: todos.md item 1 ("Handle weekends and closed days").

## Context

The status badge and the "Serving now" pills only look at the time of day (`getStatus`, `mainServing`, `espressoServing`, `isStationServing` in `app.js`, the "Time-of-day status" block). On a Saturday at 10 AM, or on Christmas Day, the site shows green **Open Now • Full Cafeteria Menu Available**. This is a correctness bug: students can walk over to a closed cafeteria because the site said it was open.

Fix: `menu.json` says which days of the week the cafeteria opens and which dates it is closed (holidays, breaks). The page shows **Closed today** on those days, with the reason when one is set.

## Scope

**In scope**
- `menu.json` `hours` gets two new optional fields: `open_days` and `closures`.
- `app.js` works out a "day status" (open day, or closed with a reason) before the time-of-day logic runs. That day status controls the badge, the schedule "Now" markers, the station pills, and the timer that re-renders the page.
- A "Reopens {day}" line so students know when to come back.
- A `?now=` URL parameter that sets the page clock, used to check the change and to preview a date.
- Manager dashboard (Hours & Settings): weekday checkboxes and a closures list editor, with validation on publish.
- README: the schema, the "How it works" section, and the manager steps.

**Out of scope**
- Different hours on different weekdays (for example short Fridays). The data shape leaves room for this later (see Constraints) but nothing is built for it.
- Closing only one station or one service (for example "Espresso Bar closed today"). Closures shut the whole cafeteria.
- Special reduced-hours days.
- Showing upcoming closures ahead of time (an announcement can do that for now).
- Using the cafeteria's time zone instead of the visitor's. The page keeps using the visitor's local time, as it does today.
- A test framework. The repo has none; checks are runtime checks using `?now=` (see Verification).

## Data shape (decision)

```jsonc
"hours": {
  "breakfast_start": "08:00", ...,          // unchanged
  "open_days": ["mon", "tue", "wed", "thu", "fri"],
  "closures": [
    { "start": "2026-12-24", "end": "2027-01-04", "label": "Winter Break" },
    { "start": "2027-01-19", "label": "Martin Luther King Jr. Day" }
  ]
}
```

- `open_days`: lowercase three-letter weekday codes. Codes are readable when someone edits the file on GitHub, unlike weekday numbers. Order does not matter. Normalization lowercases the codes, removes duplicates and drops unknown values.
- `closures[]`: `start` is required (`YYYY-MM-DD`). `end` is optional and inclusive; leaving it out means one day. `label` is optional free text shown to students. Dates are calendar days in the visitor's local time, not timestamps.

**Backward compatibility**
- If `open_days` is missing or not an array, it defaults to all seven days, which is today's behavior. A `menu.json` without the new fields behaves exactly as it does now.
- If `open_days` is an array but ends up empty (`[]`, or only unknown codes like `["xyz"]`), it is treated as a mistake and falls back to Mon–Fri (`FALLBACK_OPEN_DAYS`), the cafeteria's real schedule. Decided by the user on 2026-12-16: an empty list must not mark the cafeteria closed every day. The two defaults differ on purpose: "missing" means an old file (keep today's behavior), "empty" means a broken edit (use the real schedule).
- If `closures` is missing, it defaults to `[]`. A closure without a valid `start` date is dropped during normalization. A malformed `end`, or an `end` before `start`, is treated as a single day. Normalization never throws.
- `schema_version` stays `1`: the change only adds optional fields. An older cached `app.js` that reads a new `menu.json` ignores the new keys and keeps its time-only behavior. Its dashboard also keeps them on publish (`normalizeMenu` merges unknown `hours` keys with `Object.assign` and `buildOutput` deep-copies), so an old tab cannot wipe the closures.
- Because normalization fills the defaults before `state.published` is taken, a file without the new fields does not show as "unpublished changes" on load. Publishing it from the new dashboard writes `open_days` with all seven days, which is the same behavior made explicit.
- No hours configured: `hours` missing entirely still gets the existing time defaults plus all seven open days and no closures, so the page behaves as today.
- The shipped `menu.json` sets `open_days` to Mon–Fri (the user confirmed on 2026-12-16 that the cafeteria is closed on weekends) and `closures` to `[]`. Holiday and break dates are not known yet: the manager adds them in the dashboard. Agents must not invent holiday dates.

## Date handling rules (all phases)

Getting local dates wrong is the easiest way to reintroduce this bug, so every phase follows these rules:

- **Never parse a date-only string with `new Date('YYYY-MM-DD')` or `Date.parse`.** The spec reads date-only strings as **UTC** midnight, so in US time zones `getDate()` returns the day before. Parse with a regex into numbers and build `new Date(y, m - 1, d)` (local). A date is valid only if the built date's `getFullYear/getMonth/getDate` equal the parsed numbers (this rejects `2026-02-30`).
- **Never format with `toISOString()`** for a calendar day: it is the UTC date and is off by one in the evening. Use `localDateKey(date)` (local `getFullYear/getMonth/getDate`, zero-padded).
- **Step days with `setDate(getDate() + 1)`** on a copy, never by adding `86_400_000` ms: DST days are 23 or 25 hours long.
- Compare days as `YYYY-MM-DD` strings (fixed width, so string order is date order).
- Anything a manager can type (closure `start`, `end`, `label`) may be half-finished while the dashboard is open, because `markChanged()` re-renders the student page from un-normalized `state.menu`. Day-status code must skip a closure whose `start` is not a valid date and treat an empty or invalid `end` as `start` (`end || start`, **not** `end ?? start`: an empty date input gives `''`).
- Closure labels are manager-entered text rendered through `innerHTML`: always pass them through `esc()`.

## Constraints and alternatives

Constraints: four plain files, no build step, no dependencies (README). The manager edits through the dashboard, or through the GitHub web editor when needed, so the JSON must stay easy to edit by hand. `normalizeMenu` is the only boundary that validates and fills defaults. Logic after it trusts `state.menu` (see [[principles/boundary-discipline]]).

Data shapes considered:
1. **Chosen: `open_days` codes plus a `closures` list of ranges inside `hours`.** One concept, one place. Ranges cover breaks in a single entry. Labels give students the reason.
2. *A weekly table, `week: { mon: {breakfast_start…}, sat: null }`.* This would support different hours per day, but it multiplies the time fields by seven, makes the dashboard editor much bigger, and nobody has asked for it. Rejected for now. If per-day hours are ever needed, `open_days` can later become that table, with normalization upgrading the old form (the same pattern the code already uses for the legacy `open`/`main_close` fields).
3. *A flat list of closed date strings, `closed_dates: ["2026-12-25", …]`.* Simplest, but a two-week break needs 10+ entries and there is nowhere to put a label. Rejected.
4. *A top-level `calendar` key next to `hours`.* This splits "when are we open" across two keys. Rejected.

Status logic: rather than adding more `if` checks inside each serving helper, add one pure function that returns the day status for a date (`{ open: true }` or `{ open: false, reason, label }`). Every time-of-day helper first checks "is today an open day". When today is closed, the time-of-day logic does not run at all (see [[principles/redesign-from-first-principles]]).

Dashboard editor: **yes, it is needed.** Managers are not technical (the README walks them through every click), holidays change every term, and editing the JSON by hand is the main way the file gets broken ("The menu could not be loaded"). Without an editor the feature would rarely be kept up to date.

## Applicable skills

- `modern-web-guidance:modern-web-guidance`: native `<input type="date">` and checkbox fieldset patterns for the dashboard (phases 6–7).
- `superpowers:verification-before-completion`: before ticking each phase.

## Phases

- [x] [[plans/01-closed-days/phase-1-clock]]: one page clock with a `?now=` override (verification scaffold)
- [x] [[plans/01-closed-days/phase-2-schema]]: normalize `open_days` and `closures`, and set the `menu.json` defaults
- [x] [[plans/01-closed-days/phase-3-day-status]]: pure day-status function, wired into `getStatus`, the serving helpers and `timeKey`
- [x] [[plans/01-closed-days/phase-4-closed-ui]]: "Closed today" badge, reason, schedule cards and station pills
- [x] [[plans/01-closed-days/phase-5-reopens]]: "Reopens {day}" line
- [x] [[plans/01-closed-days/phase-6-open-days-editor]]: dashboard weekday checkboxes and validation
- [x] [[plans/01-closed-days/phase-7-closures-editor]]: dashboard closures list and validation
- [x] [[plans/01-closed-days/phase-8-docs]]: README updates

Phases 1–4 fix the bug and can ship on their own: the manager can edit `menu.json` on GitHub in the meantime. Phases 5–8 each add something on top.

## Verification

There is no build, lint or test tooling. For each phase:
- `node --check app.js` (syntax) and `node -e "JSON.parse(require('fs').readFileSync('menu.json','utf8'))"` (valid JSON).
- Serve the folder with `python3 -m http.server 8000` and load the page with `?now=` values from the matrix in [[plans/01-closed-days/testing]]. Look at the badge, the schedule cards and the station pills, and take a screenshot when something looks wrong.
- Confirm the browser console has no errors.
