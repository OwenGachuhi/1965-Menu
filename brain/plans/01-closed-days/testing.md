# Testing matrix

Back to [[plans/01-closed-days/overview]]

The repo has no test runner. Use phase 1's `?now=` parameter against a local server (`python3 -m http.server 8000`). Calendar used below: 2026-12-19 is a Saturday and 2026-12-16 is a Wednesday.

Fixture: temporarily add `{ "start": "2026-12-24", "end": "2027-01-04", "label": "Winter Break" }` and `{ "start": "2026-12-17", "label": "Staff Day" }` to `closures` (do not commit them unless a human has confirmed the dates).

| `?now=` | `open_days` | Expected badge | Extra |
| --- | --- | --- | --- |
| 2026-12-16T10:00 | Mon–Fri | Open Now | Breakfast "Now" |
| 2026-12-16T16:00 | Mon–Fri | Afternoon Hours | Espresso "Now" |
| 2026-12-16T20:00 | Mon–Fri | Currently Closed (time) | Optional "Opens tomorrow" (phase 5) |
| 2026-12-17T10:00 | Mon–Fri | Closed today | "Staff Day", reopens Friday |
| 2026-12-19T10:00 | Mon–Fri | Closed today | No label, reopens Monday |
| 2026-12-19T10:00 | missing | Open Now | Backward compatibility |
| 2026-12-24T10:00 | Mon–Fri | Closed today | "Winter Break" (first day) |
| 2027-01-04T10:00 | Mon–Fri | Closed today | Last day, inclusive |
| 2027-01-05T10:00 | Mon–Fri | Open Now | Day after the range |
| 2026-12-28T10:00 | Mon–Fri | Closed today | Reopens Tue, Jan 5 (date shown) |
| any | `[]` (file edit) | Closed today | No "Reopens", no hang. Dashboard blocks publish |
| 2026-12-16T23:59 → let 30 s tick | Mon–Fri | — | `timeKey` includes the date (check by calling the function with a fixed date) |

Also check on every closed-day row: the station pills say "Closed today", no schedule card says "Now", there are no console errors, and the badge contrast is fine on at least two themes.
