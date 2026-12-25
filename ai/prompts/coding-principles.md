# Coding Principles

> **Purpose:** Master section source for Core Principles — canonical here in the library. Paste into a project's `AGENTS.md` (as its Core Principles section) when creating it; do not copy this file into projects. The `AGENTS.md` template inlines this section — keep the two in sync.
> **Placeholders:** `{{TUTORIALS_DIR}}` below.
> Technology-specific rules are **not** restated here; they live in their own sections of the project's `AGENTS.md` (TypeScript, Testing, Svelte, Tailwind, PWA, env).

## Principles

- Speed and performance are top priority. Avoid unnecessary re-renders, computations, and DOM manipulations.
- Handle loading, empty, success, and error states.
- Follow the DRY principle: check for existing code before implementing new code; reuse it, and create small functions/components only where reuse is real.
- Prefer existing functionality and native APIs.
- Follow KISS: keep the code simple, minimal, and production grade — the bare minimum implementation that correctly achieves the functionality.
- Follow YAGNI: don't implement functionality until it is necessary.
- Must not use external packages or libraries until explicitly allowed (only built-in browser/JS APIs). Do not add dependencies without explicit approval. Framework/tooling dependencies declared in `AGENTS.md` are not "added dependencies".
- Keep files under 300 lines.
- Avoid unnecessary comments, TODOs, or commented-out code. Comment only to explain *why*, minimally.
- Avoid unnecessary abstractions, wrappers, classes, and layers.
- Use accessibility best practices: semantic HTML, ARIA attributes where needed, keyboard navigation, and screen reader support.
  - Always ensure interactive elements are keyboard accessible with visible focus states.
  - Complete cards should be clickable where the card itself is the action, while preserving semantics (a real link/button pattern, not a clickable `<div>`).
- Always provide feedback to the user: visual cues (loading spinners, progress bars) for ongoing processes, and clear success/error messages for user actions.
- Backward compatibility: after v1, ensure new features or changes do not break existing functionality. Maintain versioning and provide clear migration paths (see `AGENTS.md` Definition of Done).
- SEO: follow SEO best practices for public-facing pages (semantic structure, metadata, descriptive links/titles).
- If the work is tutorial/learning material, place it in `{{TUTORIALS_DIR}}` in proper format.
- Style rule for generated prose in projects: don't use em dash (—); use a hyphen (-) instead.
