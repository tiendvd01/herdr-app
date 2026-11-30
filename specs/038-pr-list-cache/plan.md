# Implementation Plan: Pull requests list cache

**Branch**: `038-pr-list-cache` | **Date**: 2026-11-22 | **Spec**: [spec.md](spec.md)

## Summary

The Pull requests dialog is a new `pr-flow` instance on every open, and the tracker keeps the list
(`views`, `counts`) and PR data (`live`) only in memory, so every open starts at "loading". Persist
those three maps in `localStorage` (key `listcache`) and hydrate them when the tracker is created.
The list then draws the last known rows at once; the existing 2-minute staleness check refreshes
them in the background. The loading screen is shown only when a view has no cached rows.

## Technical Context

**Language**: plain JavaScript (gpui-kit mod `mods/pr-flow`), no build.
**Storage**: mod `localStorage` (already used for `tracked`, `spaces`).
**Testing**: `node:test` for `mods/pr-flow/tracker.js` (importable, never written by tests; this
spec edits it) + `herdr-app check mods/pr-flow` + `herdr-app shot`.
**Constraints**: constitution IV (no `cx.notify()` in render, no timers), V (UI kit).
**Scope**: `tracker.js` (hydrate/persist), `main.js` (loading condition, pass store).

## Constitution Check

- I: `pr-flow` is a personal mod, editable. PASS
- II: logic stays in the mod's own `tracker.js` (not a synced lib file). PASS
- III: plain JS, `herdr-app check` gate. PASS
- IV: persisting happens after async loads, not in render. PASS
- V: no new UI. PASS

## Design

1. `createTracker({ ..., cache })` where `cache = { load, save }` (optional; absent = today's behavior).
2. Hydrate: `views` (urls, cursor, next, pages, at, error ''), `counts` (n, at, p), and `live` entries
   for the urls in those views, each flagged `partial` unless it was full.
3. Persist after `loadView`/`loadMore`/`ensureCount` finish, coalesced (skip if one is queued in the
   same tick; no timers). Bounded: newest 12 views by `at`, only PRs referenced by kept views plus
   the focused one; bodies/threads of partial rows are not stored.
4. Hydrated `at` keeps the real load time, so `viewStale`/`countStale` trigger a background reload
   with no change to the polling code.
5. `main.js` `firstLoad`: loading screen only when `vs.loading || !vs.loaded` AND the view has no
   rows; a refresh over cached rows keeps showing rows. A failed refresh keeps rows and shows the
   error note (existing `s.error`).
6. Opened PR detail: `live` entries persisted for the focused PR in full; opening shows it first,
   the existing fetch replaces it.

## Project Structure

```text
specs/038-pr-list-cache/  spec.md plan.md research.md data-model.md quickstart.md tasks.md
mods/pr-flow/tracker.js   hydrate + persist
mods/pr-flow/main.js      pass cache store, loading condition
tests/pr-list-cache.test.mjs
```

## Complexity Tracking

None.
