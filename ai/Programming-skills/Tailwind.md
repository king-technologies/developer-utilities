# Tailwind CSS Guidelines

> **Purpose:** Master section source for styling rules — canonical here in the library. Paste into a project's `AGENTS.md` (Tailwind section) if it uses Tailwind; do not copy this file into projects. The `AGENTS.md` template inlines this section — keep the two in sync.
> **Placeholders:** `{{TAILWIND_VERSION}}` (v3 or v4 — setup syntax differs: `@tailwind` directives vs `@import "tailwindcss"`).

- Style with Tailwind utility classes; reuse existing utility combinations instead of duplicating long class strings — extract a shared component/class only when a combination repeats.
- Avoid custom CSS unless a utility genuinely cannot express it; keep any custom CSS in one designated place.
- Use the project's theme tokens (colors, spacing, fonts) instead of arbitrary values; arbitrary values only for one-offs.
- Cover responsive breakpoints and visible focus states with utilities — remember interactive elements must remain keyboard accessible (see `prompts/coding-principles.md`).
- Tailwind version/setup for this project: {{TAILWIND_VERSION}}.
