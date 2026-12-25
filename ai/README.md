# AI Templates & Rules

Templates and rules copied into other projects. Each rule has **one** canonical home — other files reference it, never restate it, so copies don't drift.

## Index

| File | Purpose | Used when |
|---|---|---|
| `AGENTS.md` | Per-project instructions template | Copying a new project (placeholders at top) |
| `prompts/coding-principles.md` | Canonical coding principles | Every project, alongside `AGENTS.md` |
| `prompts/code-review.md` | Review prompt + output format | Reviewing a diff; checks against the project's rule files |
| `prompts/project-context.md` | Onboarding/context-building prompt | Starting work on an unfamiliar codebase |
| `prompts/one-liner.md` | One-shot prompt library | Ad-hoc prompts (non-coding sections included) |
| `Programming-skills/Svelte.md` | Svelte 5 rules | Svelte projects |
| `Programming-skills/Tailwind.md` | Tailwind rules | Tailwind projects |
| `Programming-skills/Typescript.md` | TypeScript rules (canonical for typing) | TypeScript projects |
| `Programming-skills/Testing.md` | Testing rules, TDD mandate (canonical for tests) | Projects with a test suite |
| `Programming-skills/env-rules.md` | Environment/secrets rules | Projects with env vars / a server runtime |
| `Programming-skills/PWA.md` | PWA/offline rules | PWA projects |

## Precedence on conflict

1. The project's own `AGENTS.md` (instantiated) + coding principles.
2. The relevant `Programming-skills/<topic>.md`.
3. Prompts in `prompts/` (they instruct; they don't override rules).

## Conventions for these templates

- `{{PLACEHOLDER}}` must be replaced when a template is instantiated; sections marked OPTIONAL are filled or deleted.
- Project-specific values (paths, app flows, commands) never go in a template — they go in the instantiated `AGENTS.md`.
