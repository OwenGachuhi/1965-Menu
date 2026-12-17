# Phase 6: Dashboard weekday checkboxes

Back to [[plans/01-closed-days/overview]]

## Goal

A manager can choose which days of the week the cafeteria opens without touching JSON.

## Changes

- `app.js` `renderSettingsPanel`, "Cafeteria Operating Hours" card: add an "Open days" fieldset with seven checkboxes (Mon…Sun, with labels written out in full for screen readers). Update the helper text so it says that the times apply on open days only.
- `onManagerInput`: add an `open_days` handler. The existing `hours` scope handler writes a single field, so give the checkboxes their own `data-type` (or scope) that rebuilds the array from the checked boxes in Monday-to-Sunday order, and then calls `markChanged()`.
- `validateMenu`: block publishing when no day is selected ("Select at least one open day"). Keep this even though an empty list now falls back to Mon–Fri: a manager who unticks everything probably made a mistake, and silently publishing Mon–Fri would surprise them.

## Data structures

None new.

## Verification

- Static: `node --check app.js`.
- Runtime: in the dashboard, untick Friday. The unpublished-changes indicator lights up. **Download menu.json** shows `open_days` without `fri`. **Discard changes** restores it. Unticking every day shows the student page behind the dialog as Mon–Fri (no errors) and gives a validation error on publish. Use the keyboard alone to move through and toggle the boxes.
