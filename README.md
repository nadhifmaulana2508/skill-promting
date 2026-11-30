# Codex Skills

Reusable Codex skills for repository setup, product planning, responsive UI, and safe SQL work. The skills live under `.agents/skills/` so this repository can be opened in Codex or their folders can be copied into another project.

## Skills

| Skill | Use it for |
| --- | --- |
| `repo-bootstrap` | Setting up a new or existing repository for Codex, with project context and only relevant local skills. |
| `product-blueprint` | Writing or updating PRDs, UX flows, ERDs, API contracts, and architecture notes from the real project. |
| `responsive-ui` | Responsive web UI; shadcn/ui for React/Next and Tailwind with PHP-rendered components for plain PHP. |
| `sql-safety` | Preventing SQL injection with parameter binding and allowlisted dynamic identifiers. |
| `antislop` + `antislop-ui` | Applying the core and UI-specific anti-generic design guidance together. |

## Shared UI preferences

- Aim for a polished, restrained shadcn/Vercel-inspired visual direction while keeping each product's identity.
- Use purposeful icons instead of emoji. Keep icon glyphs standalone, without decorative background tiles, circles, or badges.
- Keep web interfaces responsive, accessible, and complete across their important states.
- Use parameterized queries or prepared statements for SQL values; allowlist dynamic identifiers.

When these skills are copied into another project, preserve each full skill folder, including references and license files.
