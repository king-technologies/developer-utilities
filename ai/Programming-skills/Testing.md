# Testing

> **Purpose:** Canonical testing rules — copy into projects that have a test suite.
> Test-first (TDD) mandate lives here; `AGENTS.md` workflow only references it.

- TDD where practical: write the test first, then implement to pass it.
- Add meaningful tests for important logic; keep tests near the implementation (`<name>.test.ts` beside `<name>.ts`).
- Keep test data isolated, deterministic, and fake by default (fixtures/factories, no shared mutable state).
- Use real implementations only for integration/E2E tests that exist to verify wiring (no network, no wall-clock, no unseeded randomness in unit tests).
- Framework: {{TEST_FRAMEWORK}} (e.g. Vitest for unit, Playwright for E2E). Coverage target: {{COVERAGE_TARGET}}.
- Run tests through the project's Just recipes — see the Commands section of that project's `AGENTS.md`; do not restate runner commands here.
