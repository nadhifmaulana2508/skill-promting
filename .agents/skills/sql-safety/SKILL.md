---
name: sql-safety
description: Prevent SQL injection when writing, changing, or reviewing code that constructs or executes SQL queries, especially queries using user-controlled values.
---

# SQL Safety

Use this skill whenever a task adds, changes, or reviews SQL execution. Inspect the repository's database driver, ORM, and existing query conventions, then use their safe parameter-binding APIs.

## Required practices

- Bind every data value through prepared statements, parameterized queries, or an ORM API that uses bound parameters. Never concatenate or interpolate untrusted input into SQL strings.
- Treat route parameters, request bodies, headers, cookies, search terms, imported files, and stored values as untrusted when they can affect a query.
- For dynamic table names, column names, sort directions, or SQL fragments that cannot be bound as values, map input through a strict allowlist of known identifiers. Reject unknown choices.
- Use the query builder or ORM safely; raw-query helpers are safe only when they bind values rather than interpolate them.
- Keep validation and authorization checks, but do not treat validation, escaping, or quote removal as a replacement for parameterization.
- Do not add a new database library just to parameterize a query when the project already has a safe driver or ORM.

## Review focus

Trace user-controlled values through all affected query paths, including filters, search, pagination, sorting, writes, and raw SQL helpers. Fix unsafe construction at the query boundary and preserve existing behavior. If a framework's binding behavior is unclear, check its official documentation before assuming the query is safe.
