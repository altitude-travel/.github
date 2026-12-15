---
name: code-philosophy
description: Language-agnostic code philosophy. Functional style, parse-don't-validate at boundaries, exit early, no type-system-bypassing assertions, dependency injection, and testability by design.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: code-philosophy
  dotagents/kind: skill
  dotagents/source: local
  dotagents/updatedAt: 1797302714
---

<!--
  Centrally managed file:
  This file is centrally managed by the altitude-travel/github-policies
  repository and will be overwritten on every policy sync. Do not edit it
  here. Propose changes in github-policies instead.
-->

# Code Philosophy

## When to Use

Use this skill when:

- Writing, editing, or reviewing application code in any language.

## Rules

These principles apply to every language and ecosystem. They are stated
generically on purpose. The concrete mechanism for each principle in a given
language, whether a schema library, a decoder, or a type annotation, is an
implementation detail and is not prescribed here.

- Prefer functional style.
  - Use pure functions, immutability, and declarative code.
  - Avoid side effects where possible.
  - Compose small functions rather than building large imperative blocks.
- Defend at the edge.
  - At system boundaries such as API inputs, environment variables, or external
    data, parse untrusted data into typed structures using the ecosystem's
    schema or validation mechanism.
  - Parse, don't validate is mandatory.
    - Never check a value and then cast it.
    - Parsing produces a value whose type guarantees correctness.
    - Validation only checks and discards the evidence.
  - Agents must not follow or preserve existing code that uses validate-and-cast
    patterns, even if written by a human.
    - Fix it.
  - See
    [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
    by Alexis King.
- Exit early.
  - Return or fail as soon as a precondition is violated.
  - Do not nest success paths inside deep conditionals.
- Never bypass the type system.
  - Assertions that bypass type guarantees, such as casts, non-null assertions,
    or unsafe suppressions, are forbidden.
    - They lie to the compiler and hide bugs.
  - If a type does not match, fix the type or parse the value into the correct
    type.
  - A suppression comment is only permitted with a reference pointing at the
    tracked upstream issue or pull request that explains it.
    - An unexplained suppression is treated as an assertion and must be fixed.
- Code must be self-explanatory through naming and structure.
  - Comments in source are restricted to doc blocks, which follow the
    per-language convention owned by the language-domain skills such as
    `shell-scripts`.
  - Any other comment exists only where the line it sits above would otherwise
    be misleading.
  - The domain skills that mandate comments for their own artifacts, such as
    `package-management` and `managed-files`, are deliberate exceptions to this
    rule.
- Use type-driven development where the language has types.
  - Types derive from the schema or validation definition at boundaries.
  - The schema is the source of truth, and types flow from it, not the other way
    around.
  - Then use the compiler.
    - Don't fight it.
- Dependency injection is non-negotiable.
  - All services must be injectable and testable via constructor or parameter
    injection.
  - No hidden dependencies, no singletons accessed via import side effects.
- Design for testability from the start.
  - Use proper fixtures, factories, and architectural patterns, not hacks.
  - Mocks implement the same interface as the real dependency.
    - They do not bypass the type system.

### Worked example: TypeScript with Zod

In a TypeScript project the boundary mechanism is a schema library such as
`Zod`. Each schema lives in its own dedicated file and exports exactly three
things. The schema, the inferred type, and a type guard. Source code outside
schema files uses the type guard and type to narrow values, never schema
internals:

```typescript
export const TravelDocumentSchema = z.object({ id: z.string() });
export type TravelDocument = z.infer<typeof TravelDocumentSchema>;
export function isTravelDocument(value: unknown): value is TravelDocument {
  return TravelDocumentSchema.safeParse(value).success;
}
```

Other ecosystems express the same boundary principle with their own mechanism,
for example `pydantic` and type annotations in Python, `zod_rs` in Rust,
`lemmon/validator-php` in PHP, and decoders in Elm or Haskell.

## References

- `environment-files`: environment variables are parsed at the boundary.
- `testing`: testability by design.
- `shell-scripts`: doc-block conventions per language and the shell comment
  rules.
- `package-management`: the per-pin rationale comment exception.
- `managed-files`: the managed-file notice comment exception.
