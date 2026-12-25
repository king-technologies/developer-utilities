# Explain

> **Purpose:** Prompt/template for explaining code, a concept, or an error to a specific audience.
> **How to use:** Paste together with the code/text. Placeholders: `{{TARGET}}`, `{{AUDIENCE}}` (e.g. "a new joiner", "myself, briefly", "from scratch").

## Task

- Explain `{{TARGET}}` for `{{AUDIENCE}}`.
- Cover: what it does and why it exists, how it flows step by step, the key files/entry points (`path:line`), and the gotchas or non-obvious decisions.
- Ground every claim in the actual code/text provided; if something isn't determinable from it, say so.
- Skip generic background the audience already has; be concrete, not encyclopedic.

## Output format

Short headed sections (or tight bullets): **What / How it flows / Key files / Watch out for**. Length matched to `{{AUDIENCE}}` — brief unless depth was asked for.
