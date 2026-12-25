# Implement Feature

> **Purpose:** Paste-in prompt for implementing a defined feature end to end. Not copied into projects — paste this text into the chat with the requirement.
> **How to use:** Fill `{{FEATURE}}` and `{{REQUIREMENTS}}`.

## Task

- Implement `{{FEATURE}}` from `{{REQUIREMENTS}}`, following this project's `AGENTS.md` — its Workflow, Core Principles, and whichever technology sections apply to this stack.
- Inspect existing code first and reuse it; implement the smallest production-grade version that meets the requirement. No speculative features (YAGNI).
- Write/update tests (per the Testing section of `AGENTS.md`, if present), handle loading/empty/error states, and run the project's checks.

## Output format

- Summary of what was built, files changed with `path:line`.
- How it was verified (checks run + result).
- Assumptions made, placeholders left to fill, and anything out of scope.
