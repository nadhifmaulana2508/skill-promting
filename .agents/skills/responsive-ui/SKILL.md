---
name: responsive-ui
description: Create or edit website and web app interfaces with responsive behavior by default. Use shadcn/ui for new React or Next.js UIs and meaningful standalone icons instead of emoji.
---

# Responsive UI

When creating or changing a website or web app interface, make it work well across phone, tablet, and desktop sizes by default. Treat responsive behavior as part of the requested UI, without asking the user to repeat it. Follow any explicit device or layout constraints they provide.

## Implementation

- Inspect the existing app, styles, and design conventions first. Extend the project's current approach instead of introducing a new framework or dependency for responsiveness.
- For a new React or Next.js UI, use shadcn/ui as the default component system. Preserve an established component system in existing projects and use the project's framework when it is not React-based.
- For a new plain PHP web UI, prefer Tailwind CSS and build accessible server-rendered components in PHP templates with lightweight JavaScript as needed. Use shadcn/ui as a visual and interaction reference; do not add React just to import its component code. If the project is Laravel with a supported frontend, choose the shadcn setup that matches that actual stack.
- Use a polished, restrained visual direction inspired by shadcn and Vercel: neutral surfaces, clear type hierarchy, purposeful spacing, subtle borders, restrained radii, and a deliberate accent. Keep the identity appropriate to the product.
- Use relevant icons from the project's existing icon package instead of emoji. Keep icon glyphs standalone without decorative tiles, circles, badges, or colored backgrounds; use icons only when they clarify an action or concept.
- Prefer fluid sizing and content-driven breakpoints. Use grid/flex layouts, `minmax()`, `clamp()`, and wrapping where they fit. Avoid fixed page widths and fixed heights that cause clipping; constrain content with sensible max widths.
- Check that navigation, columns, cards, forms, dialogs, tables, and media adapt to the available space. Reflow or provide an intentional narrow-screen treatment where side-by-side layouts no longer fit.
- Prevent accidental horizontal overflow. Ensure long words, code, and media have an appropriate wrapping, scrolling, or sizing behavior.
- Keep text readable and controls usable with touch, keyboard, and pointer input. Preserve visible focus, labels, and accessible names while adapting layouts.
- Keep the existing product behavior and visual direction; do not add features just to demonstrate responsive techniques.

## Review

- When a preview or browser is available, inspect representative narrow phone, tablet, desktop, and wide desktop widths. Include orientation or zoom checks when relevant to the interface.
- Look for clipped content, overlapping controls, unintended horizontal scrolling, awkward blank space, unreadable text, and touch targets that are too small. Fix issues in the relevant component or layout.
- If the project has a viewport meta tag, preserve or add the standard device-width configuration. Do not claim responsive verification unless you actually inspected the relevant sizes.
- Choose breakpoints based on where the content needs to change, rather than assuming one universal breakpoint set. Follow the project's existing breakpoint tokens when available.
