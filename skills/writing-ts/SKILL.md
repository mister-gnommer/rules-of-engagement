---
name: writing-ts
ver: 6
description: TypeScript code style rules. Use whenever creating or editing TypeScript code (.ts, .tsx, .mts, .cts files).
---

# Writing TypeScript

## Built-ins
Prefer language/runtime built-ins over hand-rolled equivalents (e.g. `for await` over manual stream readers).

Write for the project's configured runtime and lib target. Don't hand-roll workarounds for features the target lacks — say so instead.

## Conditionals
Always use braces `{}` for `if` statements, even single-line ones.

Split nested ternaries and conditions that mix `&&`, `||`, `??`, or `?:` into named checks or guard clauses. Preserve short-circuit behavior.

## Object.assign
Avoid `Object.assign()`. If it can't be avoided, add a comment explaining why it is safe.

## Type Assertions
Avoid type assertions (`as`, `!`, `<Type>`). If one is unavoidable, add a comment explaining why it is safe.

## Return Types
Always declare explicit return types on function and method signatures (e.g. `fn(): Promise<boolean>`). Inline callbacks (e.g. `.map(x => x.id)`) may omit them.

## JSDoc
Document every function with JSDoc; only trivial one-liners may be skipped. The reader checks the JSDoc against the body once, then relies on the JSDoc alone on later visits, so it must say what the function is for, not restate its types.

- **Summary**: one or two sentences, starting with a verb phrase naming the function's main job as a caller sees it (what it returns, changes or renders). Secondary properties (accessibility, caching, error handling) go in a later sentence, only if a caller needs them. Go longer only when the function is genuinely tricky.
- **`@param` / `@returns`**: only when they add something beyond the name and TS type; don't describe object shapes.
- Don't use `@throws`, `@example` or other advanced tags.

Example:

```ts
/**
 * Merges user settings over defaults, dropping keys the schema no longer knows.
 * @param settings raw settings loaded from disk
 * @returns settings safe to pass to the app
 */
function normalizeSettings(settings: RawSettings): Settings {
```

For a `SearchResults` component, write "Renders the search results list with sort controls.", not "Ensures filter controls have accessible labels."

### Backfilling docs
Write JSDoc only for functions you add or edit. Don't document untouched functions on your own; if a file you're working in has undocumented functions, ask once per task whether to backfill them.
