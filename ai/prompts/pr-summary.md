# PR / Commit Summary

> **Purpose:** Prompt/template for generating a PR description or commit message from a diff.
> **How to use:** Paste together with the diff (or diff range) in `{{DIFF}}`. Placeholders: `{{DIFF}}`, `{{TEST_EVIDENCE}}` (optional).

## Task

- Summarize the change in `{{DIFF}}`.
- Derive everything from the diff itself — never invent changes, motivation, or test results that aren't shown. Mark anything unknown as `TODO:`.
- Group changes by area/file; call out new dependencies, API changes, migrations, or behavior changes explicitly.

## Output format

```text
<title: short imperative summary>

## Summary
<1-3 sentences: what and why>

## Changes
- <file/area>: <what changed>

## Testing
<commands run + result, from {{TEST_EVIDENCE}} or "TODO: not run">

## Risks / rollback
<what could break; how to revert>
```
