# Optimize

> **Purpose:** Prompt/template for a focused performance optimization.
> **How to use:** Paste together with the target code and any measurements/profiling in `{{METRICS}}`. Placeholders: `{{TARGET}}`, `{{GOAL}}` (e.g. load time, bundle size, query time, re-renders).

## Task

- Optimize `{{TARGET}}` for `{{GOAL}}`, following the project's `AGENTS.md` and `prompts/coding-principles.md`.
- Measure first: name the bottleneck from `{{METRICS}}` (profile, timing, bundle report). If there is no measurement, say what to measure instead of optimizing blindly.
- Make the smallest change that addresses that bottleneck. No unrelated refactors, no new dependencies.
- Preserve existing behavior and outputs exactly.

## Output format

- Bottleneck and the evidence for it.
- Changes made, each with `path:line` and one line on why it helps.
- Before/after measurement, or explicitly "not measured — expected effect: ...".
- Risks or follow-ups worth a separate change.
