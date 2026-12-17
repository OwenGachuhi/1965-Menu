# Phase 8: README updates

Back to [[plans/01-closed-days/overview]]

## Goal

The README matches the new behavior, for both managers and maintainers.

## Changes

- `README.md`:
  - "How it works → Live status badge": add the "Closed today" state (a day not in the open days, or a closed date), with the reason and the "Reopens …" line, and say that it is checked before the time of day.
  - `menu.json` structure: add `open_days` (`"mon"`…`"sun"`, all days when missing, Mon–Fri when empty) and `closures[]` (`start`, optional inclusive `end`, `label`, dates as `YYYY-MM-DD` in local time).
  - Part 3 "Everyday use": add a step for setting open days and adding a holiday or break in Hours & Settings, and remind managers to publish afterward.
  - "Preview on your own computer": add the `?now=2026-12-25T12:00` preview parameter.
- Also check the opening paragraph ("today's hours, a live open / closed badge") so it still reads correctly.

## Data structures

None.

## Verification

- Read the README against the running site: every step and label it names exists, with the same wording.
- `menu.json` examples in the README parse as valid JSON when copied out.
