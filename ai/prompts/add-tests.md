# Add Tests

> **Purpose:** Paste-in prompt for adding tests to existing code. Not copied into projects — paste this text into the chat with the target file(s).
> **How to use:** Fill `{{TARGET}}` and optionally `{{CASES}}` (otherwise infer the important cases).

## Task

- Add tests for `{{TARGET}}` following the Testing section of this project's `AGENTS.md` (canonical there: near the implementation, fake/deterministic data, project's test framework). If `AGENTS.md` has no Testing section, use: meaningful tests for important logic, isolated deterministic fake data, tests beside the code, framework already used by the project.
- Test behavior and outputs, not implementation details.
- Cover the important paths: happy path, edge cases, empty/null inputs, and error cases — as applicable to `{{CASES}}`.
- Do not change production code unless a test exposes a bug; if it does, stop and report the bug instead of silently fixing it.

## Output format

- Tests added, grouped by case, with `path:line`.
- Cases deliberately not covered, and why.
- Test run result (command used + pass/fail count).
