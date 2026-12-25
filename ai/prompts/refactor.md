# Refactor

> **Purpose:** Prompt/template for a behavior-preserving refactor.
> **How to use:** Paste together with the target code. Placeholders: `{{TARGET}}`, `{{GOAL}}` (e.g. readability, remove duplication, smaller files).

## Task

- Refactor `{{TARGET}}` to achieve `{{GOAL}}`, following the project's `AGENTS.md` and `prompts/coding-principles.md`.
- Behavior must not change: no output, API, or UX changes (unless `{{ALLOW_BEHAVIOR_CHANGE}}` explicitly says otherwise).
- Work in small, mechanical steps; reuse existing code instead of adding new abstractions.
- Ensure tests pass before and after the refactor, running checks via the project's commands. If there is no test coverage for the target, say so before refactoring.

## Output format

- What changed structurally, per file, with `path:line`.
- Confirmation that behavior is preserved and how it was verified (tests run + result).
- Anything you wanted to refactor but left for a separate change, and why.
