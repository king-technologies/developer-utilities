# Debug

> **Purpose:** Paste-in prompt for diagnosing and fixing a bug. Not copied into projects — paste this text into the chat with the error/logs.
> **How to use:** Fill `{{PROBLEM}}`, `{{ERROR}}` (error/log output), and expected vs actual behavior.

## Task

- Diagnose `{{PROBLEM}}`, following this project's `AGENTS.md`.
- Reproduce first: exact steps and error. If it cannot be reproduced from the given information, say what is missing instead of guessing a fix.
- Trace to the root cause; fix that cause with the smallest change — do not patch symptoms or refactor unrelated code.
- Add a regression test that fails without the fix and passes with it (per the Testing section of `AGENTS.md`, if present), and run the relevant checks via the project's commands.

## Output format

- Root cause, with `path:line` evidence.
- Fix made (or, if not fixing, the exact fix to apply).
- Regression test added and its result.
- Anything still unverified.
