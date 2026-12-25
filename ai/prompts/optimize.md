# Optimize

> **Purpose:** Paste-in prompt for a focused performance optimization. Not copied into projects — paste this text into the chat with the target code.
> **How to use:** Fill `{{TARGET}}`, `{{GOAL}}` (e.g. load time, bundle size, query time, re-renders), and `{{METRICS}}` (measurements/profiling, if any).

## Task

- Optimize `{{TARGET}}` for `{{GOAL}}`, following this project's `AGENTS.md`.
- Measure first: name the bottleneck from `{{METRICS}}` (profile, timing, bundle report). If there is no measurement, say what to measure instead of optimizing blindly.
- Make the smallest change that addresses that bottleneck. No unrelated refactors, no new dependencies.
- Preserve existing behavior and outputs exactly.

## Output format

- Bottleneck and the evidence for it.
- Changes made, each with `path:line` and one line on why it helps.
- Before/after measurement, or explicitly "not measured — expected effect: ...".
- Risks or follow-ups worth a separate change.
