# Thailand trip planner

Two independent visual versions of the same interactive planner:

- `version-1/`: clean white-and-blue original design.
- `version-2/`: cream, sage and small botanical/Thai illustrations.

Both versions share `app.js`, `app.css`, and the same browser localStorage data. The existing wedding-budget root is not changed.

## Features

- Three views: itinerary, expenses, packing checklist.
- February 1–14 two-week calendar; February 2–12 trip, 10 nights.
- Korea/Bangkok flight-time toggle, departure countdown.
- Hotel names linked to expense entries; no overnight stay on February 12.
- Editable category accordions, only lodging grouped by destination.
- One/two-person display, unit/total calculation, delete confirmation and undo.
- Local JSON backup/import. Data is not synchronized across devices.

## Privacy

This repository is public. The app contains the trip dates and initial budget amounts. Reservation numbers, ticket numbers, booking references, email addresses, original tickets and documents are not included. `noindex` is a crawler hint, not access control. Changes typed into the app remain in the current browser and are not written to GitHub.

Initial airfare is the previously confirmed TWO-person total: KRW 1,007,414. VALA: KRW 570,897 for 2 nights. Putahracsa: KRW 713,002 for 2 nights. Other initial figures are editable planning allowances, not quotes.
