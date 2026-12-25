# AI Templates & Rules

Master library of rules and prompts for other projects — **lean model: each project gets exactly one rules file (`AGENTS.md`), and prompts are pasted in on demand. No folders are copied into projects.**

## How to use in a project

```text
<project>/
  AGENTS.md     <- the ONLY rules file (see below)
  ...code...
```

1. Copy `ai/AGENTS.md` to the project's root as `AGENTS.md`.
2. Fill every `{{...}}` placeholder (stack, commands, test framework, ...).
3. Delete each section marked OPTIONAL that doesn't apply (e.g. Svelte, PWA, env).
4. Done — the agent reads that one file. Do not create `prompts/` or `Programming-skills/` folders in the project.

For a task, paste ONE prompt from `prompts/` into the chat with its placeholders filled (`{{TARGET}}`, `{{ERROR}}`, `{{DIFF}}`, ...). Prompts reference sections of the project's `AGENTS.md` and assume nothing else exists in the project.

## Library index

| File | Role |
|---|---|
| `AGENTS.md` | Single-file per-project template: copy in, fill placeholders, delete N/A sections |
| `prompts/coding-principles.md` | Master section source: Core Principles (canonical here; inlined in the template) |
| `Programming-skills/Typescript.md` | Master section source: TypeScript rules |
| `Programming-skills/Testing.md` | Master section source: Testing rules, TDD mandate |
| `Programming-skills/Svelte.md` | Master section source: Svelte 5 rules |
| `Programming-skills/Tailwind.md` | Master section source: Tailwind rules |
| `Programming-skills/env-rules.md` | Master section source: Environment & secrets rules |
| `Programming-skills/PWA.md` | Master section source: PWA/offline rules |
| `prompts/code-review.md` | Paste-in: review a diff against the project's `AGENTS.md` |
| `prompts/optimize.md` | Paste-in: performance optimization with measurements |
| `prompts/debug.md` | Paste-in: reproduce, root-cause, fix a bug |
| `prompts/refactor.md` | Paste-in: behavior-preserving refactor |
| `prompts/add-tests.md` | Paste-in: add tests for a target |
| `prompts/implement-feature.md` | Paste-in: implement a feature from requirements |
| `prompts/explain.md` | Paste-in: explain code/concepts to an audience |
| `prompts/pr-summary.md` | Paste-in: PR/commit text generated from a diff |
| `prompts/project-context.md` | Paste-in: build project context when onboarding |
| `prompts/one-liner.md` | One-shot prompt library (includes non-coding prompts) |

## Precedence

The project's `AGENTS.md` is the only rules file in a project and wins over any pasted prompt. Prompts instruct; they never override `AGENTS.md`.

## Keeping things in sync

Each section inlined in the `AGENTS.md` template has a canonical master section file (table above). Edit the section file first, then update the matching section in the template — never edit only one. Instantiated projects are refreshed manually by re-copying the template sections they use.

## Conventions for these templates

- `{{PLACEHOLDER}}` must be replaced when a template/prompt is instantiated; OPTIONAL sections are filled or deleted.
- Project-specific values (paths, app flows, commands) never go in master files — they go in the instantiated `AGENTS.md`.
