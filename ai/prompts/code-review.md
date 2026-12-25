# Code Review

> **Purpose:** Paste-in prompt for reviewing code in a project. Not copied into projects — paste this text into the chat with the diff/files.
> **How to use:** Fill `{{TARGET}}` (diff, files, or PR). This prompt checks the code against the project's `AGENTS.md`; it assumes no other rules files exist in the project.

## Checklist

- All rules in this project's `AGENTS.md` (Core Principles + the applicable technology sections) are followed.
- Code is simple, clean, readable, and well-structured.
- No dead or unused code (flag it; removal is a follow-up fix, not part of the review itself).
- Tests exist for important logic and follow the Testing section of `AGENTS.md`, if present.
- No unrelated changes in the diff.

## Output format

Report findings grouped by severity, each with `path:line` and a one-line fix suggestion:

1. **Blocking** — breaks functionality, violates a stated rule, or introduces a security/secrets problem.
2. **Should fix** — correctness, performance, accessibility, or maintainability issues.
3. **Suggestion** — optional improvements.

End with a one-line verdict: approve, approve with fixes, or request changes.
