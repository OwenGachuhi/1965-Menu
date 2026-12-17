# Testing matrix

Back to [[plans/01-closed-days/overview]]

The repo has no test runner. Use phase 1's `?now=` parameter against a local server (`python3 -m http.server 8000`). Calendar used below: 2026-12-19 is a Saturday and 2026-12-16 is a Wednesday.

Fixture: temporarily add `{ "start": "2026-12-24", "end": "2027-01-04", "label": "Winter Break" }` and `{ "start": "2026-12-17", "label": "Staff Day" }` to `closures` (do not commit them unless a human has confirmed the dates).

| `?now=` | `open_days` | Expected badge | Extra |
| --- | --- | --- | --- |
| 2026-12-16T10:00 | Mon–Fri | Open Now | Breakfast "Now" |
| 2026-12-16T16:00 | Mon–Fri | Afternoon Hours | Espresso "Now" |
| 2026-12-16T20:00 | Mon–Fri | Currently Closed (time) | Optional "Opens tomorrow" (phase 5) |
| 2026-12-17T10:00 | Mon–Fri | Closed today | "Staff Day", "Reopens tomorrow" (today closed, tomorrow open) |
| 2026-12-19T10:00 | Mon–Fri | Closed today | No label, reopens Monday |
| 2026-12-19T10:00 | missing | Open Now | Backward compatibility |
| 2026-12-24T10:00 | Mon–Fri | Closed today | "Winter Break" (first day) |
| 2027-01-04T10:00 | Mon–Fri | Closed today | Last day, inclusive |
| 2027-01-05T10:00 | Mon–Fri | Open Now | Day after the range |
| 2026-12-28T10:00 | Mon–Fri | Closed today | Reopens Tue, Jan 5 (date shown) |
| 2026-12-19T10:00 | `[]` (file edit) | Closed today | "Reopens Monday" (falls back to the following weekday), no hang. Dashboard blocks publish |
| 2026-12-16T10:00 | `[]` (file edit) | Closed today | "Reopens tomorrow" (following weekday) |
| 2026-12-18T23:59, wait ~90 s | Mon–Fri | Currently Closed → Closed today | Midnight rollover re-renders without reload (clock runs from phase 1) |
| 2026-12-23T22:30 | Mon–Fri | Currently Closed (time) | Evening before a closure: still today's date, not tomorrow's (UTC off-by-one guard) |
| 2027-06-01T10:00, extra closure 2027-05-15 → 2027-08-31 | Mon–Fri | Closed today | Long break: "Reopens Wednesday, Sep 1" (beyond 60 days) |
| 2027-03-13T10:00 | Mon–Fri | Closed today | DST weekend: reopens Monday |
| any, dashboard open, closure being typed | Mon–Fri | No errors | Empty start or end mid-edit does not throw |

Run the whole matrix once with the computer's time zone set to a UTC− zone (for example America/Los_Angeles) and once to a UTC+ zone (for example Asia/Tokyo). The results must be identical, because everything is local.

Also check on every closed-day row: the station pills say "Closed today", no schedule card says "Now", there are no console errors, and the badge contrast is fine on at least two themes.
