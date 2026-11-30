# Feature Specification: Pull requests list cache

**Feature Branch**: `038-pr-list-cache` (no git branch; work on master)

**Created**: 2026-11-22

**Status**: Draft

**Input**: User description: "pull request đang không có cache, chuyển space khác rồi back về space cũ mở lại vẫn phải loading lại" (the Pull requests dialog has no cache: switch to another space, come back to the old one, open it again, and it loads from scratch)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Reopen Pull requests and see the list at once (Priority: P1)

A user opens Pull requests in a space, sees the list, closes it (or switches to another space and later returns). Opening Pull requests again in that space shows the last known list immediately instead of a loading state.

**Why this priority**: This is the whole complaint: waiting for a full reload every time the dialog opens or the space changes.

**Independent Test**: Open Pull requests in space A and wait for the list. Close it, switch to space B, switch back to A, open Pull requests. The list (rows, counts, filters, scroll-independent content) appears with no loading screen.

**Acceptance Scenarios**:

1. **Given** space A's list was loaded before, **When** the user closes the dialog and reopens it, **Then** the previous rows and the Open/Merged counts show immediately.
2. **Given** the user switched to space B and back to A, **When** they open Pull requests, **Then** A's list shows immediately with A's own filters and opened PR.
3. **Given** the list is shown from cache, **When** the cached data is older than the normal refresh age, **Then** it refreshes quietly in the background and rows update in place, with no full-screen loading state.

---

### User Story 2 - Cached data is never mistaken for fresh data wrongly (Priority: P2)

Cached rows must not hide changes. When a refresh finishes, the list reflects the real state; a failed refresh keeps the cached rows and says so.

**Why this priority**: A cache that shows wrong PR state is worse than loading.

**Independent Test**: Reopen with a cached list, change a PR on GitHub (merge it), and see the row update after the background refresh.

**Acceptance Scenarios**:

1. **Given** a cached list is shown, **When** the background refresh succeeds, **Then** rows, counts and statuses match GitHub.
2. **Given** a cached list is shown and the refresh fails (offline, gh error), **When** it finishes, **Then** the cached rows stay visible with a small error note, not an empty or loading screen.

---

### User Story 3 - Cache survives app restart (Priority: P3)

After restarting Herdr, the first open of Pull requests in a space that was loaded before shows the last known list at once, then refreshes.

**Why this priority**: Nice to have; the main pain is within a session.

**Independent Test**: Load a list, restart Herdr, open Pull requests: rows appear immediately.

**Acceptance Scenarios**:

1. **Given** a list was loaded in an earlier run, **When** the user opens Pull requests after restart, **Then** the last known rows show at once and refresh in the background.

---

### Edge Cases

- A space with a never-loaded list still shows the loading state once (first load).
- Two spaces on the same repo and same filters share the same cached list.
- Cache entries for a repo/filter the user no longer uses must not grow without bound.
- A PR opened in detail view: reopening shows its last known detail at once, then refreshes.
- The space's folder moves to another repo: the old repo's cache is not shown for the new one.
- Empty result (0 PRs) is also cached and shown at once.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Reopening Pull requests for a repo and filter that was loaded before MUST show the last known rows and counts immediately, with no full loading state.
- **FR-002**: Switching to another space and back MUST NOT discard the list of the original space.
- **FR-003**: When cached data is shown, the system MUST refresh it in the background if it is older than the normal refresh age, and update rows in place.
- **FR-004**: A failed background refresh MUST keep the cached rows and show a brief error note.
- **FR-005**: The cache MUST be keyed by repo and view (state and scope), so different repos or filters never show each other's rows.
- **FR-006**: The loading state MUST appear only when there is nothing cached for the current repo and view.
- **FR-007**: The cache SHOULD persist across app restarts, and MUST stay bounded in size (old entries dropped).
- **FR-008**: Partially loaded rows (no files, body or comments) stay partial; opening a PR still fetches it in full, showing its cached detail first if present.

### Key Entities

- **List cache entry**: rows, counts, loaded page count and time of last successful load for one repo and view.
- **PR detail cache**: last known full data of an opened PR.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Reopening a previously loaded Pull requests list shows rows within 200 ms, with no loading screen.
- **SC-002**: After switching away from a space and back, the list shows at once in 100% of cases where it was loaded before.
- **SC-003**: After a background refresh, the shown list matches GitHub with no manual action.
- **SC-004**: The loading screen appears at most once per repo and view (first ever load).

## Assumptions

- The dialog is a fresh instance on each open, so the in-memory list is lost today; the cache lives outside the dialog instance.
- Existing refresh timings (shown view reloads every 2 min, opened PR polled) stay as they are.
- The cache is per machine and holds only data the user can already see through their gh accounts.
- Inbox and other readers of PR data are out of scope.
