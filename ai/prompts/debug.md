# Debug

> **Purpose:** Prompt/template for diagnosing and fixing a bug.
> **How to use:** Paste together with the error/logs in `{{ERROR}}` and the expected vs actual behavior. Placeholders: `{{PROBLEM}}`, `{{ERROR}}`.

## Task

- Diagnose `{{PROBLEM}}`, following the project's `AGENTS.md` and `prompts/coding-principles.md`.
- Reproduce first: exact steps and error. If it cannot be reproduced from the given information, say what is missing instead of guessing a fix.
- Trace to the root cause; fix that cause with the smallest change — do not patch symptoms or refactor unrelated code.
- Add a regression test that fails without the fix and passes with it (per `Programming-skills/Testing.md`), and run the relevant checks via the project's commands.

## Output format

- Root cause, with `path:line` evidence.
- Fix made (or, if not fixing, the exact fix to apply).
- Regression test added and its result.
- Anything still unverified.
