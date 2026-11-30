# Tasks: Pull requests list cache

## Phase 1: Foundational

- [x] T001 Add optional `cache` ({load, save}) param to `createTracker` in mods/pr-flow/tracker.js; hydrate `views`, `counts`, `live` from it (invalid JSON or `v` != 1 = empty)
- [x] T002 Persist after `loadView`, `loadMore`, `ensureCount` finish in mods/pr-flow/tracker.js: max 12 views (newest `at`), only PRs of kept views plus the focused one

## Phase 2: User Story 1 - reopen shows the list at once (P1)

- [x] T003 [US1] Pass `cache` store (localStorage key `listcache`, try/catch) to `createTracker` in mods/pr-flow/main.js
- [x] T004 [US1] Change `firstLoad` in mods/pr-flow/main.js so the loading screen shows only when the view has no cached rows
- [x] T005 [US1] Add tests in tests/pr-list-cache.test.mjs: hydrate shows rows with `loaded` true; persist bound of 12 views; corrupt cache ignored

## Phase 3: User Story 2 - refresh and errors (P2)

- [x] T006 [US2] Verify stale hydrated view reloads in the background and a failed reload keeps rows with `error` set (test in tests/pr-list-cache.test.mjs)

## Phase 4: User Story 3 - restart (P3)

- [x] T007 [US3] Covered by localStorage persistence; verify manually per quickstart.md

## Phase 5: Polish

- [x] T008 Run `herdr-app check mods/pr-flow` and the unit tests; add a short spec 038 note to CLAUDE.md under the `pr-flow` bullet
