# AGENTS.md — Project Template

> **Purpose:** Per-project instructions copied to a project's root as `AGENTS.md`.
> **Placeholders:** Replace every `{{...}}` before use; delete sections marked OPTIONAL if they don't apply.
> **Rules:** Copy `prompts/coding-principles.md` alongside this file — it is the single source for coding principles. Technology-specific rules live in `Programming-skills/<topic>.md`; do not restate them here.

## Stack

- **Framework**: {{FRAMEWORK}} (e.g. SvelteKit latest stable with `adapter-static`)
- **Language**: {{LANGUAGE}} (TypeScript strict mode)
- **Package Manager**: {{PACKAGE_MANAGER}} (e.g. bun)
- **Styling**: {{CSS_FRAMEWORK}} (e.g. Tailwind CSS latest)
- **Task runner**: Just — reuse shared recipes from `just-support`; do not create duplicate recipes.

## Architecture

Organize code by feature (adapt to the framework's conventions):

`src/lib/features/<feature>/`

Keep each feature self-contained and use the simplest structure required.

Example:

```text
features/
  engine/
    engine.ts
    engine.test.ts
```

## Data & Content

<!-- OPTIONAL: fill with data sources, content model, and where content lives — or delete this section. -->

## Layout & Navigation

<!-- OPTIONAL: fill with layout structure, routing, and navigation conventions — or delete this section. -->

## Performance

<!-- OPTIONAL: fill with project-specific performance budgets/constraints beyond prompts/coding-principles.md — or delete this section. -->

## Commands

- Use **Just** for all development, testing, formatting, and linting commands.
- Reuse shared recipes through `just-support`.
- Do not run equivalent commands directly when a Just recipe exists.
- {{PROJECT_COMMANDS}} (e.g. `just dev`, `just test`, `just lint`, `just build`)

## Workflow

1. Inspect the existing code.
2. Find the simplest solution.
3. Reuse existing code.
4. Write/update tests first where `Programming-skills/Testing.md` applies, then implement.
5. Implement only the required changes.
6. Run checks through Just.
7. Fix issues and avoid unrelated changes.

## Definition of Done

- Requirement works correctly.
- Tests pass.
- No unnecessary abstractions or dependencies (see `prompts/coding-principles.md`).
- No client-side state or storage boundary violations.
- Offline contract intact (core flow works without network) — if applicable.
- Backward compatibility and SEO requirements from `prompts/coding-principles.md` are met where applicable.
- No unrelated changes.
