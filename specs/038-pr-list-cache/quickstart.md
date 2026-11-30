# Quickstart / validation

1. `node --import ./tests/setup.mjs --test 'tests/*.test.mjs'` passes (incl. `pr-list-cache`).
2. `herdr-app check mods/pr-flow` passes; `mods/pr-flow` has no `.error`.
3. In the app: open Pull requests in space A, wait for rows; close; open again: rows at once.
4. Switch to space B and back, open: rows at once, no loading screen.
5. Merge/close a PR on GitHub, reopen after > 2 min: row updates in place.
6. `herdr-app shot` right after opening to confirm no loading screen.
