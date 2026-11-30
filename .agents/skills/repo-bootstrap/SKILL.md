---
name: repo-bootstrap
description: Initialize a new source-code repository for Codex by recording verified project context and adding only the relevant project-local skills. Use for new repository scaffolding or first-time Codex setup, not routine changes in an established project.
---

# Repository Bootstrap

Use this workflow when the user asks to create or initialize a source-code repository. Set it up so a fresh Codex chat opened at the repository root can understand the project, and so reusable skills needed by that project are available in the repo.

## Bootstrap

- Honor the requested repository path and stack. If no path is given, use the current workspace. Do not create a remote repository unless the user explicitly asks for one.
- For an existing project, first learn how it actually works from its code and data model. Inspect the README, manifests, routes/controllers, relevant views, migrations/schema, and existing docs as applicable. Treat the code and schema as the source of truth for current behavior; distinguish current behavior from proposed changes and mark uncertain inferences.
- Inspect the generated files and environment before documenting or changing them. Preserve existing project instructions and files; update them instead of replacing them blindly.
- Create or update a concise root `AGENTS.md` with verified project purpose, stack, important directories, setup/run commands, and relevant conventions. Include only facts known from the user's brief or repository. Mark unresolved choices as open instead of guessing.
- For a small project, keep the useful context in `AGENTS.md`. For a larger project, add a focused `docs/PROJECT.md` for architecture and current scope, then link to it from `AGENTS.md`. Keep both accurate as architecture or workflows change.
- Add a short `README.md` with purpose and setup instructions when the repository does not already have one. Do not create duplicate documentation.

## Product and UI setup

- For a product app with user workflows or a meaningful data model, include the installed `product-blueprint` skill under `.agents/skills/`. Use it to create or update a concise PRD from the user's brief and the existing project; mark assumptions and open questions instead of inventing details.
- Save PRDs, ERDs, user journeys, and related product artifacts inside the repository. Follow an existing documentation convention; otherwise use `docs/product/` (for example, `docs/product/PRD.md`, `docs/product/ERD.md`, and `docs/product/UX-FLOWS.md`). Add an ERD from the actual migrations/schema when the app stores related data. Avoid empty boilerplate and keep the artifacts consistent with the code.
- For a website or web app, design a clear, current-feeling UI around the product's actual users and tasks. Make responsive behavior, accessibility, and complete interaction states part of the baseline. Apply the local `antislop` and `antislop-ui` skills when creating or changing visual design; do not rely on generic AI templates or fashionable decoration without product purpose.
- For React or Next.js UI, use shadcn/ui as the default component system for a new project. For a new plain PHP web UI, prefer Tailwind CSS and implement accessible server-rendered components in PHP templates, using shadcn as a visual and interaction reference. Do not add React just to import its component code. For Laravel or another supported frontend, choose setup that fits the actual stack. Respect an established component system; do not add or migrate UI libraries without a clear need.
- Aim for a polished, restrained shadcn/Vercel-inspired visual direction: neutral surfaces, clear type hierarchy, purposeful spacing, subtle borders, restrained radii, and a deliberate accent that fits the product.
- Use meaningful icons from the project's icon set instead of emoji. Keep icon glyphs standalone without a decorative tile, circle, badge, or colored background. For a new shadcn/ui project, use its established icon package consistently.
- For every project that accesses a SQL database, require parameterized queries, prepared statements, or ORM APIs that bind values. Never concatenate or interpolate untrusted input into SQL. Allowlist dynamic table or column identifiers because query parameters cannot bind identifiers.

## Project-local skills

- Add shared skills under the repository's `.agents/skills/` directory. Copy from the installed personal skills so the repo carries the full skill folder and any referenced resources; do not create stubs or symlinks.
- For a website or web app with a user interface, include the installed `responsive-ui` skill and the `antislop` and `antislop-ui` skills. Preserve the core and UI skill references/resources. Do not add UI-specific skills to a backend-only or non-UI repository.
- Include `product-blueprint` for product apps with user workflows or meaningful data, including backend apps that need requirements or data modeling. Skip it for simple libraries, scripts, and repositories with no product or data-design needs.
- Include `sql-safety` in any repository that constructs or executes SQL. Preserve the full skill folder so future chats apply its parameter-binding and allowlist guidance to database changes.
- Include other installed skills only when they directly match the requested project's technology or recurring workflow. Keep the set small and relevant.
- In `AGENTS.md`, tell Codex which local skills apply to which work. Follow each skill's own invocation rules and do not change global preferences as part of repository setup.
- Record applicable project conventions in the generated root `AGENTS.md`: shadcn/ui for new React/Next.js UI; Tailwind and PHP-rendered components for plain PHP UI; the restrained shadcn/Vercel-inspired visual direction; meaningful non-emoji icons without decorative backgrounds; and parameterized SQL for database access.
- Add a short documentation index to the generated root `AGENTS.md` that points future chats to the product documents in the repo. Update those documents when a meaningful product-scope or data-model change makes them stale.
- If a required skill is not installed, report that clearly rather than generating a fake substitute.

## Fresh-chat context

Codex reads repository `AGENTS.md` at the start of a chat when the repository is the working directory. Make that file a useful orientation, not a transcript: explain what the project does, how to run it, and where key parts live. Update project context when major architecture or workflow changes make the existing description stale.

Finish by summarizing the files created or updated, the skills included, and any setup choice that remains unresolved.
