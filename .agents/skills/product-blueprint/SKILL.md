---
name: product-blueprint
description: Plan or document software products through concise PRDs, user journeys, UX requirements, ERDs, API contracts, and architecture notes. Use when scoping an app, defining features, modeling data, or preparing implementation docs.
---

# Product Blueprint

Turn a product idea or existing application into clear, implementation-ready requirements and design documents. Choose only the artifacts that help with the user's request or the project's complexity; do not generate a document set just to fill a template.

## Ground the work

- Inspect the existing repository and follow its stack, terminology, and documentation conventions.
- When working from an existing project, inspect the relevant source, routes, configuration, migrations/schema, and current docs before writing. Treat implementation and schema as evidence of current behavior; clearly separate the as-is system from proposed product changes.
- Separate user-provided facts from assumptions and unresolved questions. Never invent customer research, metrics, legal requirements, or product behavior.
- Keep the brief concise and actionable. Resolve routine details from context; surface decisions that would change scope, permissions, data handling, or architecture.
- When the user wants to implement immediately, use the blueprint to guide the work without turning a documentation step into a blocker.

## Product and UX

- A useful PRD covers the problem, target users, goals and non-goals, scope, key workflows, functional requirements, acceptance criteria, dependencies, and open questions. Include success measures only when they are supplied or grounded in real product data.
- Describe user journeys and screen requirements around the tasks people need to complete. Specify navigation, permissions, validation, empty/loading/error/success states, and responsive behavior where relevant.
- Make UI decisions that support the product's identity and users: clear hierarchy, understandable controls, accessible interaction, and layouts that work across devices. Avoid generic visual templates and decorative trends without a product reason.
- For a new React or Next.js interface, use shadcn/ui as the default component system; preserve an existing system or the chosen non-React framework. Use meaningful icons instead of emoji, and keep the icon itself free of decorative background tiles, circles, or badges.
- For plain PHP interfaces, prefer Tailwind CSS and PHP-rendered components, using shadcn's interaction patterns and a polished, restrained Vercel-like visual direction as inspiration. Choose the implementation that matches the actual framework; do not add React only to obtain a component library.
- For web interfaces, apply the project's `responsive-ui`, `antislop`, and `antislop-ui` skills when available, following their invocation rules.

## Data and technical design

- Create an ERD when the product has meaningful persistent data or the user asks for one. Derive entities and relationships from real workflows; document key fields, primary/foreign keys, cardinality, optionality, uniqueness, ownership, and important lifecycle behavior.
- Prefer Mermaid `erDiagram` in Markdown when the repository supports it. Match the actual database and existing schema; identify uncertain fields or constraints as assumptions.
- Add API contracts, integration boundaries, or architecture notes only when the system needs them or the user requests them. Keep each artifact consistent with the PRD and data model.
- For an existing application, compare proposals with current code and migrations before describing them as implemented facts.
- Treat SQL injection prevention as a baseline data-access requirement: bind all values through prepared statements, parameterized queries, or safe ORM APIs. Never interpolate untrusted input into SQL; allowlist dynamic identifiers.
- When the task also changes executable queries or data-access code, apply the project's `sql-safety` skill if available.

## Keep documents useful

- Save product documents inside the repository. Follow its existing documentation convention; otherwise use `docs/product/` with clear names such as `PRD.md`, `UX-FLOWS.md`, and `ERD.md`.
- Link related artifacts and update them when the corresponding scope or schema changes. Do not duplicate the whole PRD in `AGENTS.md`; keep `AGENTS.md` as a short project orientation that points to the product docs.
- State what is ready to implement and what still needs a product decision.
