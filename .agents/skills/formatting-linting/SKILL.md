---
name: formatting-linting
description: The format and lint pipeline order, the role of each tool, and the shell script gates.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: formatting-linting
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

# Formatting and Linting

## When to Use

Use this skill when:

- Running formatters or linters, or when configuring code quality tooling.

## Rules

### 1. Order

`Prettier` first, covering the file types `Biome` does not support (HTML, MDX,
LESS, and friends), `Biome` second and the only authority for every file type it
covers (including Markdown, YAML, and SCSS), then the ecosystem-specific
formatters, then `shfmt` and `ShellCheck` for shell scripts.

### 2. Prettier

`pnpm exec prettier --prose-wrap always --write .` for formatting and `--check`
for linting, and it runs in every repository. Its reach is bounded by the
policy-deployed `.prettierignore` (the lockfile and every file type `Biome`
covers are ignored), so the two tools never disagree on the same file.

### 3. Biome

The format step is `pnpm exec biome check --write .` (formatting plus safe lint
fixes). The lint step is `pnpm exec biome check .`. The GitHub PR annotations
reporter activates automatically when `CI=true`. `Biome` runs against the whole
project and formats every file type it covers, including Markdown, YAML, and
SCSS. The base config rewraps Markdown prose at the configured line width
(`markdown.formatter.proseWrap: "always"`), mirroring the `--prose-wrap always`
flag the `Prettier` step still passes for MDX. The base config also disables the
formatter, linter, and assist for `pnpm-lock.yaml` and `CLAUDE.md` via
overrides. The lockfile is Dependabot's, and `CLAUDE.md` is a pure symlink
pointing at `AGENTS.md`, so no formatter or linter should touch either file. The
overrides survive repository-level `files.includes` and `overrides`. Exclusions
for generated files, build output, and dependencies go into `biome.json` (which
honours `.gitignore` via `vcs.useIgnoreFile`). Keep those patterns in sync with
`.gitignore`, `.dockerignore`, and documentation.

### 4. Ecosystem-specific formatters

- When `Package.swift` exists, the format step runs `swiftformat .`.
  - The lint step runs `swiftformat . --lint` and, on macOS only, SwiftLint
    (`--strict`, GitHub reporter in CI).
  - The local `.swiftformat` and `.swiftlint.yml` configs stay repository-owned.
- When `*.tf` files exist, the format step runs `terraform fmt -recursive`.
  - The lint step runs `terraform fmt -check -recursive` and then
    `terraform init -backend=false -upgrade -input=false` plus
    `terraform validate`.

### 5. Shell scripts

Files are discovered by the `common.sh` `list_shell_scripts` helper (whole tree,
gitignored paths excluded, uncommitted files included). Format step runs
`shfmt -i 2 -l -w -s`, and lint step runs `shfmt -i 2 -s -d` and
`shellcheck -x --source-path="$HOME" --severity=warning --shell=bash` over that
list. Extensionless scripts fall outside `.sh` discovery. Name scripts with the
`.sh` extension so the gates cover them, and remediate an existing extensionless
script by renaming it to `*.sh` in the same change that adopts the standard for
it.

### 6. Markdown frontmatter

The base config parses frontmatter (`markdown.parser.frontmatter`), so
frontmatter-carrying Markdown such as skill definitions keeps its YAML metadata
intact while the body formats normally.

### 7. Biome useImportType rule

Disabled (`"off"`) in `biome.json`. `Biome`'s default recommended ruleset
promotes value imports to `import type`, which erases class tokens at compile
time and breaks NestJS dependency injection at runtime. This rule must remain
off in all repositories.

### 8. biome.base.json is policy-managed

This file is deployed by the `github-policies` repository and will be
overwritten on every policy sync. Do not modify it directly. Changes to shared
formatting or linting rules must go through the `github-policies` template.
Repo-specific overrides belong in `biome.json` via
`"extends": ["./biome.base.json"]`.

### 9. Scripts are policy-managed

Every file the automation deploys is overwritten on every policy sync, including
`scripts/format.sh`, `scripts/lint.sh`, and `scripts/common.sh`, plus any
per-repository override files. Propose changes in the `github-policies`
repository, never in a receiving repository.

## References

- `shell-scripts`: the `shfmt` and `ShellCheck` steps.
- `managed-files`: `scripts/format.sh`, `scripts/lint.sh`, and `biome.base.json`
  are policy-deployed.
- `ci-cd`: the lint script's CI annotation behaviour.
