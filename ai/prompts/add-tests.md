# Add Tests

> **Purpose:** Prompt/template for adding tests to existing code.
> **How to use:** Paste together with the target file(s). Placeholders: `{{TARGET}}`, `{{CASES}}` (optional; otherwise infer the important cases).

## Task

- Add tests for `{{TARGET}}` following `Programming-skills/Testing.md` (canonical: near the implementation, fake/deterministic data, project's test framework).
- Test behavior and outputs, not implementation details.
- Cover the important paths: happy path, edge cases, empty/null inputs, and error cases — as applicable to `{{CASES}}`.
- Do not change production code unless a test exposes a bug; if it does, stop and report the bug instead of silently fixing it.

## Output format

- Tests added, grouped by case, with `path:line`.
- Cases deliberately not covered, and why.
- Test run result (command used + pass/fail count).
