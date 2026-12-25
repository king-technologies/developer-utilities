# TypeScript Guidelines

> **Purpose:** TypeScript rules — canonical source for typing. Copy only into TypeScript projects.
> Referenced by `prompts/coding-principles.md`; typing rules are not restated there.

- Use strict TypeScript (`strict: true` in `tsconfig.json`).
- Use a recent, pinned TypeScript version per project (recorded in `package.json`) — do not float to "latest" mid-project.
- Prefer inferred types; add explicit annotations only where inference is unclear or at public boundaries.
- Define shared/domain types in one common location per project (e.g. `app.d.ts` for SvelteKit `App.*` globals, otherwise a shared `types/` module) — define once, import everywhere.
- Never use `any`, `@ts-ignore`, or `@ts-nocheck`, and never suppress/ignore TypeScript errors.
- Handle errors and nullable values explicitly.
