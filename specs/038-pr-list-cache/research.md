# Research: Pull requests list cache

- **Decision**: persist in the mod's `localStorage`. **Why**: already used for `tracked`; survives
  dialog close and app restart; no new files. **Alternatives**: `shared()` (lost on restart, shared
  across mods, size unclear); keep the dialog instance alive (breaks `mod.open` toggle semantics).
- **Decision**: hydrate inside `createTracker`. **Why**: one place owns `views/counts/live`; UI code
  unchanged except the loading condition. **Alternatives**: cache in `main.js` (duplicates state).
- **Decision**: keep real `at` on hydrate. **Why**: staleness logic then refreshes old caches for free.
- **Decision**: bound to 12 views, drop bodies of partial rows. **Why**: localStorage size and speed.
- **Root cause confirmed**: `firstLoad` in `main.js` is true while `vs.loading` even with rows, and
  the tracker starts empty on each open.
