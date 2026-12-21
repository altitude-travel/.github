---
name: package-management
description: pnpm as the package manager, the canonical package.json and pnpm-workspace.yaml shapes, strict engine enforcement, supply-chain settings, and lock file rules.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: package-management
  dotagents/kind: skill
  dotagents/source: local
  dotagents/updatedAt: 1797750620
---

<!--
  Centrally managed file:
  This file is centrally managed by the altitude-travel/github-policies
  repository and will be overwritten on every policy sync. Do not edit it
  here. Propose changes in github-policies instead.
-->

# Package Management

## When to Use

Use this skill when:

- Working with `package.json`, `pnpm-workspace.yaml`, dependencies, the
  `Node.js` toolchain, or install commands.

## Rules

### 1. Core rules

- Use `pnpm` as the package manager.
  - Do not use `corepack` for this.
- Prefer `pnpm exec` over `pnpm dlx`.
- In documentation and READMEs, write `pnpm` script invocations in the short
  form `pnpm <script>`. The long form `pnpm run <script>` is reserved for CI
  workflow YAML (with `--if-present`), not for prose or code examples.
- `package.json` is the single source of truth for the `Node.js` version (the
  `engines` field) and the `pnpm` version (the `packageManager` field).
  - Do not add `.nvmrc`, `.node-version`, or a `.npmrc` with engine settings.
  - Do not hardcode `node-version` in workflows.
- Always use `--frozen-lockfile` in CI and containers.
- The `format`, `lint`, `build`, and `test` scripts delegate to
  `bash ./scripts/<name>.sh` where they exist.

### 2. Engine enforcement

`pnpm-workspace.yaml` carries `engineStrict: true`, and `package.json` declares
`devEngines` with both keys failing hard on mismatch (`onFail: "error"`).
Install on an incompatible toolchain must fail. The `packageManager` key is an
array of accepted managers. The first entry admits `pnpm` with a major-floor
range, and the last entry is an npm fallback with its own major-floor range so
that tooling which shells out to npm internally can still install. The `runtime`
key names `node` with the same range as `engines.node`. Installs fail on
toolchain mismatch.

### 3. Supply-chain settings

Every `pnpm-workspace.yaml` sets `autoInstallPeers: true`,
`dedupePeerDependents: true`, `strictPeerDependencies: true`, and a
`minimumReleaseAge` cooldown in minutes with `minimumReleaseAgeStrict: true` and
no excludes.

### 4. Manifest and workspace shapes

Every repository with a `package.json` follows the canonical shapes. The exact
`packageManager` pin lives in `package.json`, the Node range in `engines`, and
the `devEngines` array as described above. Every `pnpm-workspace.yaml` orders
`engineStrict` first, then the supply-chain keys, then a blank line, then
`overrides`, then `allowBuilds`, `packages`, and `catalog` where applicable,
with any other keys last. Every `overrides` pin carries a rationale comment
explaining why the pin exists and which ranges it satisfies.

- Every package name uses the organisation scope `@altitude-travel/<name>`,
  where repository roots use the repository name and workspace members use their
  directory or feature name.
  - Only the organisation `.github` repository is public, and every other
    manifest sets `"private": true`.
- The identity fields `version`, `description`, `keywords`, and
  `"license": "PROPRIETARY"` are mandatory on every manifest.
  - `type: module` applies where the toolchain is ESM.
  - Repositories whose framework requires CommonJS (for example a NestJS API)
    omit it.
  - Workspace members point `repository`, `bugs`, and `homepage` at the
    repository that owns them.
- `format` and `lint` are mandatory and delegate to `bash ./scripts/<name>.sh`.
  - `build` exists only where the repository is buildable.
  - `test` exists where source code that tests could cover exists, because where
    source exists, tests should too.
  - This delegation binds repository roots, and workspace members manage their
    own `format` and `lint` scripts without `scripts/` directories.
- Manifests order their keys with identity fields first (`name`, `version`,
  `description`, `keywords`, `license`, `private`, `type`), then `repository`,
  `bugs`, and `homepage`, then `scripts`, then `dependencies`,
  `peerDependencies`, and `devDependencies`, then package-specific configuration
  blocks in alphabetical order, then the toolchain fields (`packageManager`,
  `engines`, `devEngines`) last.

### 5. README prerequisites wording

Repositories with a `package.json` document their toolchain prerequisites in the
README by pointing at the declaring fields rather than quoting values. A
`Node.js` link with a note that the version is declared in the `engines` field
of `package.json` (mirrored in `devEngines`), and a `pnpm` link with a note that
the exact version is pinned in the `packageManager` field of `package.json`.

## References

- `ci-cd`: workflows derive the toolchain from `package.json`.
- `formatting-linting`: the format and lint scripts.
- `code-philosophy`: the general source-comment rule that the per-pin rationale
  comment is a deliberate exception to.
