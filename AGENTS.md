# Notes for AI assistants

My Trips ("Mes voyages"): a list of past and future trips, with a map of countries, a timeline and travel stats. Live at https://marl75.github.io/mes-voyages/. Little used, on hold.

## Do not confuse with Trip Book

[Trip Book](https://github.com/Marl75/trip-book) is a **different app**: one trip in detail (flights, stays, transfers, pinned places, days), shared with companions. Flights, hotels, places → Trip Book. List of destinations, countries visited, stats → My Trips (this repo). If unclear, ask.

## Firebase

- Since December 2026 this app has its own Firebase project, **`my-trips-u7hz6`** (`users/{uid}/destinations`), set in `.firebaserc`. `firebase deploy` from this repo only touches that project.
- Trip Book uses `mes-voyages-acea0` (the id keeps an old name). A copy of the 15 destinations is still there; nothing was deleted.

## Conventions

- Plain HTML/CSS/JS, no build step; offline service worker (`sw.js`).
- Tests: `node tests/logic.test.js` (also run by GitHub Actions on every push).
