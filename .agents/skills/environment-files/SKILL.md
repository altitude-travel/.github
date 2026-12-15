---
name: environment-files
description: The .env.example and .env contract, gitignore rules, the ban on hardcoded fallbacks, and value quoting.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: environment-files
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

# Environment Files

## When to Use

Use this skill when:

- Working with `.env` files or environment variables in source code, workflows,
  or containers.

## Rules

- `.env.example` is the sole documentary basis for environment variables.
- `.env` is the runtime source of truth (gitignored).
- No other `.env.*` files are permitted (no `.env.test`, `.env.local`,
  `.env.staging`, and similar variants).
- `.gitignore` must use `.env.*` with a `!.env.example` exception.
- Source code must NEVER use fallback values for environment variables (for
  example `process.env.FOO || "default"` or
  `import.meta.env.VITE_FOO || "http://localhost:3000"`).
  - The `.env` file is the sole runtime source of truth.
  - Fallbacks mask misconfiguration, cause silent failures, and create
    divergence between environments.
  - If a variable is required, fail loudly when it is missing.
- All values in `.env`, `.env.example`, and workflow `.env` blocks must be
  quoted with double quotes, except bare numeric values (integers and decimals).
  - Booleans (`true`/`false`), URLs, empty strings, and all other values are
    strings and must be quoted.

## References

- `ci-cd`: workflow `.env` blocks follow the same quoting rules.
- `code-philosophy`: no hardcoded env fallbacks.
  - Parse env at the boundary.
