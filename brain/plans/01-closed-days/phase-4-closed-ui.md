# Phase 4: "Closed today" badge, reason, cards and pills

Back to [[plans/01-closed-days/overview]]

## Goal

A student can tell at a glance that the cafeteria is closed **today**, not just closed at this hour, and why.

## Changes

- `app.js` `STATUS.closed_today`: the label is "Closed today • Viewing Menu", with a calendar-off style icon from the pinned Lucide set (`calendar-x` or similar; check that it exists in that version). Red styling, like `closed`, so the status colors keep their meaning across tabs.
- `renderStatusBanner`: when the day is closed and has a closure label, show it next to the badge (for example "Winter Break"), escaped with `esc()` (manager-entered text going into `innerHTML`). A weekday closure, or a closure with an empty label, shows no extra text. Put the label in the same `role="status"` element, or one linked to it, so screen readers announce it.
- Schedule cards: keep showing the usual times (students still want them) but mark none of them "Now". Consider dimming the cards on closed days. Decide visually and avoid low contrast.
- `stationHeader` pill: show "Closed today" instead of "Not serving right now" when the day is closed.
- `README` STATUS list: left for phase 8.

## Data structures

None new. This phase only reads `DayStatus`.

## Verification

- Static: `node --check app.js`.
- Runtime: a closure labeled `<b>Test</b>` shows the literal text, not bold. screenshots at `?now=` Saturday 10:00 (no label) and on a date inside a labeled closure (label shown) on the All Stations tab and on one station tab with a different theme. Check the badge contrast on each theme. Use a screen reader or check the accessibility tree to confirm the badge text, including the label, is announced. Check a regular weekday for regressions.
