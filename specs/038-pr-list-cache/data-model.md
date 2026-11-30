# Data Model

`localStorage["listcache"]` = `{ v: 1, views: { [repo|state|scope]: {urls, cursor, next, pages, at} },
counts: { [key]: {n, at, p} }, prs: { [url]: pr (list fields only; full for the focused PR) } }`.
Rules: max 12 views (newest `at`); `prs` only for urls in kept views or the focused PR; invalid JSON or
`v` mismatch = ignored (empty cache).
