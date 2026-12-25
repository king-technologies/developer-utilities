# TypeScript Guidelines

> **Purpose:** Master section source for typing rules — canonical here in the library. Paste into a project's `AGENTS.md` (TypeScript section) if the project is TypeScript; do not copy this file into projects. The `AGENTS.md` template inlines this section — keep the two in sync.
> Typing rules are not restated in Core Principles.

- Use strict TypeScript (`strict: true` in `tsconfig.json`).
- Use a recent, pinned TypeScript version per project (recorded in `package.json`) — do not float to "latest" mid-project.
- Prefer inferred types; add explicit annotations only where inference is unclear or at public boundaries.
- Define shared/domain types in one common location per project (e.g. `app.d.ts` for SvelteKit `App.*` globals, otherwise a shared `types/` module) — define once, import everywhere.
- Never use `any`, `@ts-ignore`, or `@ts-nocheck`, and never suppress/ignore TypeScript errors.
- Handle errors and nullable values explicitly.
