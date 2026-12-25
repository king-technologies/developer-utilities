# AGENTS.md — Project Template

> **How to use (lean model):** Copy this ONE file to a project's root as `AGENTS.md`. Fill every `{{...}}` placeholder, and delete each section marked OPTIONAL that doesn't apply. That single file is the project's only rules file — no `prompts/` or `Programming-skills/` folders are copied into projects.
> **Sources:** In the master library (`ai/`), each section below has a canonical section file (`prompts/coding-principles.md`, `Programming-skills/<topic>.md`). Those files are the source of truth; this template's inlined sections are assembled copies — when a section file changes, sync its section here.
> **Prompts:** Task prompts (`code-review`, `optimize`, `debug`, ...) are NOT copied into projects. Paste one from `ai/prompts/` into the chat when needed; they reference sections of this file.

## Stack

- **Framework**: {{FRAMEWORK}} (e.g. SvelteKit latest stable with `adapter-static`)
- **Language**: {{LANGUAGE}} (TypeScript strict mode)
- **Package Manager**: {{PACKAGE_MANAGER}} (e.g. bun)
- **Styling**: {{CSS_FRAMEWORK}} (e.g. Tailwind CSS latest)
- **Task runner**: Just — reuse shared recipes from `just-support`; do not create duplicate recipes.

## Architecture

Organize code by feature (adapt to the framework's conventions):

`src/lib/features/<feature>/`

Keep each feature self-contained and use the simplest structure required.

Example:

```text
features/
  engine/
    engine.ts
    engine.test.ts
```

## Core Principles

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

## TypeScript

<!-- OPTIONAL: delete this section if the project is not TypeScript. Source: Programming-skills/Typescript.md -->

- Use strict TypeScript (`strict: true` in `tsconfig.json`).
- Use a recent, pinned TypeScript version per project (recorded in `package.json`) — do not float to "latest" mid-project.
- Prefer inferred types; add explicit annotations only where inference is unclear or at public boundaries.
- Define shared/domain types in one common location per project (e.g. `app.d.ts` for SvelteKit `App.*` globals, otherwise a shared `types/` module) — define once, import everywhere.
- Never use `any`, `@ts-ignore`, or `@ts-nocheck`, and never suppress/ignore TypeScript errors.
- Handle errors and nullable values explicitly.

## Testing

<!-- OPTIONAL: delete this section if the project has no test suite. Source: Programming-skills/Testing.md -->

- TDD where practical: write the test first, then implement to pass it.
- Add meaningful tests for important logic; keep tests near the implementation (`<name>.test.ts` beside `<name>.ts`).
- Keep test data isolated, deterministic, and fake by default (fixtures/factories, no shared mutable state).
- Use real implementations only for integration/E2E tests that exist to verify wiring (no network, no wall-clock, no unseeded randomness in unit tests).
- Framework: {{TEST_FRAMEWORK}} (e.g. Vitest for unit, Playwright for E2E). Coverage target: {{COVERAGE_TARGET}}.
- Run tests through the project's Just recipes — see the Commands section of that project's `AGENTS.md`; do not restate runner commands here.

## Svelte

<!-- OPTIONAL: delete this section if the project is not Svelte. Source: Programming-skills/Svelte.md -->

- `app.d.ts` holds only SvelteKit's `App.*` global interfaces; domain/shared types go in the project's common types location (see the TypeScript section above).
- Use semantic HTML and accessible controls; touch targets must be one-hand usable on a phone.

### `$state`

Only use the `$state` rune for variables that should be _reactive_ — in other words, variables that cause an `$effect`, `$derived` or template expression to update. Everything else can be a normal variable.

Objects and arrays (`$state({...})` or `$state([...])`) are made deeply reactive, meaning mutation will trigger updates. This has a trade-off: in exchange for fine-grained reactivity, the objects must be proxied, which has performance overhead. In cases where you're dealing with large objects that are only ever reassigned (rather than mutated), use `$state.raw` instead. This is often the case with API responses, for example.

### `$derived`

To compute something from state, use `$derived` rather than `$effect`:

```js
// do this
let square = $derived(num * num);

// don't do this
let square;

$effect(() => {
  square = num * num;
});
```

> [!NOTE] `$derived` is given an expression, _not_ a function. If you need to use a function (because the expression is complex, for example) use `$derived.by`.

Deriveds are writable — you can assign to them, just like `$state`, except that they will re-evaluate when their expression changes.

If the derived expression is an object or array, it will be returned as-is — it is _not_ made deeply reactive. You can, however, use `$state` inside `$derived.by` in the rare cases that you need this.

### `$effect`

Effects are an escape hatch and should mostly be avoided. In particular, avoid updating state inside effects.

- If you need to sync state to an external library such as D3, it is often neater to use `{@attach ...}`
- If you need to run some code in response to user interaction, put the code directly in an event handler or use a function binding as appropriate
- If you need to log values for debugging purposes, use `$inspect`
- If you need to observe something external to Svelte, use `createSubscriber`

Never wrap the contents of an effect in `if (browser) {...}` or similar — effects do not run on the server.

### `$props`

Treat props as though they will change. For example, values that depend on props should usually use `$derived`:

```js
// @errors: 2451
let { type } = $props();

// do this
let color = $derived(type === "danger" ? "red" : "green");

// don't do this — `color` will not update if `type` changes
let color = type === "danger" ? "red" : "green";
```

### `$inspect.trace`

`$inspect.trace` is a debugging tool for reactivity. If something is not updating properly or running more than it should you can add `$inspect.trace(label)` as the first line of an `$effect` or `$derived.by` (or any function they call) to trace their dependencies and discover which one triggered an update.

### `#key` block

While the `#key` block is useful when you want transitions/animations to run when a certain expression changes, it can be very expensive — it unmounts every element/component inside each time, so should be used sparingly. Instead of using `#key` to cause expressions in a child component's `<script>` block to re-run, for example, consider wrapping those expressions in `$derived`.

### Events

Any element attribute starting with `on` is treated as an event listener:

```svelte
<button onclick={() => {...}}>click me</button>

<!-- attribute shorthand also works -->
<button {onclick}>...</button>

<!-- so do spread attributes -->
<button {...props}>...</button>
```

If you need to attach listeners to `window` or `document` you can use `<svelte:window>` and `<svelte:document>`:

```svelte
<svelte:window onkeydown={...} />
<svelte:document onvisibilitychange={...} />
```

Avoid using `onMount` or `$effect` for this.

### Snippets

Snippets are a way to define reusable chunks of markup that can be instantiated with the `{@render ...}` tag, or passed to components as props. They must be declared within the template.

```svelte
{#snippet greeting(name)}
	<p>hello {name}!</p>
{/snippet}

{@render greeting('world')}
```

> [!NOTE] Snippets declared at the top level of a component (i.e. not inside elements or blocks) can be referenced inside `<script>`. A snippet that doesn't reference component state is also available in a `<script module>`, in which case it can be exported for use by other components.

### Each blocks

Prefer to use keyed each blocks — this improves performance by allowing Svelte to surgically insert or remove items rather than updating the DOM belonging to existing items.

> [!NOTE] The key _must_ uniquely identify the object. Do not use the index as a key.

Avoid destructuring if you need to mutate the item (with something like `bind:value={item.count}`, for example).

### Styling

- Style with Tailwind utilities wherever possible (see the Tailwind section below, the canonical styling rules); this avoids most CSS-scoping pitfalls.

### Context

Consider using context instead of declaring state in a shared module. This will scope the state to the part of the app that needs it, and eliminate the possibility of it leaking between users when server-side rendering.

Use `createContext` rather than `setContext` and `getContext`, as it provides type safety.

### Async Svelte

If using version 5.36 or higher, you can use await expressions and hydratable to use promises directly inside components. Note that these require the `experimental.async` option to be enabled in the plugin options in `vite.config.js` or in the `svelte.config.js` as they are not yet considered fully stable.

## Tailwind CSS

<!-- OPTIONAL: delete this section if the project does not use Tailwind. Source: Programming-skills/Tailwind.md -->

- Style with Tailwind utility classes; reuse existing utility combinations instead of duplicating long class strings — extract a shared component/class only when a combination repeats.
- Avoid custom CSS unless a utility genuinely cannot express it; keep any custom CSS in one designated place.
- Use the project's theme tokens (colors, spacing, fonts) instead of arbitrary values; arbitrary values only for one-offs.
- Cover responsive breakpoints and visible focus states with utilities — remember interactive elements must remain keyboard accessible (see the Core Principles section above).
- Tailwind version/setup for this project: {{TAILWIND_VERSION}}.

## Environment & Secrets

<!-- OPTIONAL: delete this section if the project has no environment variables / server runtime. Source: Programming-skills/env-rules.md -->

- Local development should run through Docker/Docker Compose where the project defines containers; dependencies should not be installed ad hoc on the host. If the project does not use Docker, follow its `AGENTS.md` Commands instead.
- Use a `.env` file for environment variables and secrets. Never hardcode secrets in code, and never commit `.env`.
- Local `.env` files must not contain production keys or real secrets — use placeholder/fake values locally.
- Secrets belong only on the server, never shipped to the client: expose to the client only explicitly public variables (e.g. `PUBLIC_*`), and keep everything else server-side.

## PWA & Offline

<!-- OPTIONAL: delete this section if the project is not a PWA. Source: Programming-skills/PWA.md -->

- Precaching: the app shell and critical assets are precached by the service worker; heavy media (videos, lazy chunks) is cache-first at runtime.
- Offline contract: the core flow must complete with the network off after the first visit. Verify this explicitly (DevTools offline / airplane mode) before calling a feature done.
- Keep the precache small: no unused assets; media is precached only if the core flow needs it offline.
- Manifest and icons stay in sync with the app's branding (name, colors, icons).
- Service-worker updates: ship an explicit update strategy (e.g. prompt-to-refresh or skip-waiting on deploy) so users don't run stale shells indefinitely.
- Placeholders: core offline flow = `{{CORE_OFFLINE_FLOW}}`; precached assets = `{{PRECACHE_ASSETS}}`.

## Data & Content

<!-- OPTIONAL: fill with data sources, content model, and where content lives — or delete this section. -->

## Layout & Navigation

<!-- OPTIONAL: fill with layout structure, routing, and navigation conventions — or delete this section. -->

## Performance

<!-- OPTIONAL: fill with project-specific performance budgets/constraints beyond Core Principles above — or delete this section. -->

## Commands

- Use **Just** for all development, testing, formatting, and linting commands.
- Reuse shared recipes through `just-support`.
- Do not run equivalent commands directly when a Just recipe exists.
- {{PROJECT_COMMANDS}} (e.g. `just dev`, `just test`, `just lint`, `just build`)

## Workflow

1. Inspect the existing code.
2. Find the simplest solution.
3. Reuse existing code.
4. Write/update tests first where the Testing section above applies, then implement.
5. Implement only the required changes.
6. Run checks through Just.
7. Fix issues and avoid unrelated changes.

## Definition of Done

- Requirement works correctly.
- Tests pass.
- No unnecessary abstractions or dependencies (see Core Principles above).
- No client-side state or storage boundary violations.
- Offline contract intact (core flow works without network) — if applicable.
- Backward compatibility and SEO requirements from Core Principles above are met where applicable.
- No unrelated changes.
