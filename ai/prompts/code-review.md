# Code Review

> **Purpose:** Prompt/template for reviewing code in a project.
> **How to use:** Paste into the agent together with the target diff/files. This file does not restate the rules — it checks the code against them.

## Checklist

- All rules in the project's `AGENTS.md`, `prompts/coding-principles.md`, and relevant `Programming-skills/<topic>.md` are followed.
- Code is simple, clean, readable, and well-structured.
- No dead or unused code (flag it; removal is a follow-up fix, not part of the review itself).
- Tests exist for important logic and follow `Programming-skills/Testing.md`.
- No unrelated changes in the diff.

## Output format

Report findings grouped by severity, each with `path:line` and a one-line fix suggestion:

1. **Blocking** — breaks functionality, violates a stated rule, or introduces a security/secrets problem.
2. **Should fix** — correctness, performance, accessibility, or maintainability issues.
3. **Suggestion** — optional improvements.

End with a one-line verdict: approve, approve with fixes, or request changes.
