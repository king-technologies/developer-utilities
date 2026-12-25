# Implement Feature

> **Purpose:** Prompt/template for implementing a defined feature end to end.
> **How to use:** Paste together with the requirement in `{{REQUIREMENTS}}`. Placeholders: `{{FEATURE}}`, `{{REQUIREMENTS}}`.

## Task

- Implement `{{FEATURE}}` from `{{REQUIREMENTS}}`, following the project's `AGENTS.md` workflow and `prompts/coding-principles.md`, plus the relevant `Programming-skills/<topic>.md` for the stack in use.
- Inspect existing code first and reuse it; implement the smallest production-grade version that meets the requirement. No speculative features (YAGNI).
- Write/update tests per `Programming-skills/Testing.md`, handle loading/empty/error states, and run the project's checks.

## Output format

- Summary of what was built, files changed with `path:line`.
- How it was verified (checks run + result).
- Assumptions made, placeholders left to fill, and anything out of scope.
