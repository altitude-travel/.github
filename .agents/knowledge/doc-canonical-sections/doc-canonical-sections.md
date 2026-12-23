---
context: search-only
createdAt: 1797704446
id: doc-canonical-sections
kind: note
summary: Which AGENTS.md and README.md sections are canonical across org repos, with the exact canonical wording each must carry.
tags: documentation, canonical, agents, readme
title: Canonical doc sections
updatedAt: 1797868083
---

<!--
  Centrally managed file:
  This file is centrally managed by the altitude-travel/github-policies
  repository and will be overwritten on every policy sync. Do not edit it
  here. Propose changes in github-policies instead.
-->

# Canonical doc sections

Some sections of `AGENTS.md` and `README.md` are canonical. The wording below is
the single source of truth and is the target state for every organisation
repository. Everything else is repo-specific and substantiated against the repo
at write time. This note quotes the canonical wording so nobody has to
interpret. The shape rules for the non-canonical sections (Layout, Commands,
Tooling, Conventions, Open topics) are owned by the `documentation` org skill.

Where a canonical sentence or paragraph allows repo-specific additions, the
canonical wording comes first, verbatim, as its own paragraph. Repo-specific
content follows as a new paragraph, never inline in the same paragraph.

## Canonical AGENTS.md sections

- `## Standards`: the precedence sentence plus the deployed-manifest sentence,
  exactly:

  > The rules in this file and in `.agents/` are authoritative. Change them
  > deliberately, in those files. The organisation-level standards live in
  > `AGENTS.base.md`. Deployed organisation files change only via pull requests
  > in the `github-policies` repository.

- `## CI/CD and releases`: one of these variants, stating triggers, what CD
  does, and one Dependabot line. No job lists, paths, or action versions. Detail
  lives in the `ci-cd` skill. The canonical sentences are:

  CI only:

  ```
  CI runs on every pull request and on manual dispatch. There is no CD. Dependabot runs monthly.
  ```

  CD only:

  ```
  CD runs on pushes to `main` and on manual dispatch. There is no CI. Dependabot runs monthly.
  ```

  CI and CD:

  ```
  CI runs on every pull request and on manual dispatch. CD runs on pushes to `main` and on manual dispatch. Dependabot runs monthly.
  ```

  No workflows:

  ```
  This repository has no CI or CD workflows of its own. Dependabot is configured org-wide and runs monthly. There is no release process.
  ```

- `## Guardrails`: repo-specific hard rules only, plus the standing gate rule,
  exactly:

  > - Plan first and get explicit approval before making changes, and pass the
  >   gates named in the `quality-gates` skill.

- `## References`: two `###` subsections, `Organisation level` then
  `Repository level`, so each entry's authority is visible at a glance. The
  organisation-level entries are:

  > - `AGENTS.base.md`: the organisation-wide agent standards, deployed by
  >   `github-policies`.
  > - `.agents/agents.md`: the agent protocol entry point.
  > - `.agents/knowledge/organisation-reference/`: the org-wide reference notes.

  Repository-level entries name the repo overview and the repo's own notes,
  skills, agents, and `README.md`. Agents read and follow every reference
  relevant to the current task.

## Canonical README.md sections

- `## Development`: the script table with the `format` and `lint` gate rows
  first, then the canonical gate sentence, exactly. The gate list itself is
  owned by the `quality-gates` skill, so the sentence defers to it and never
  enumerates a different set. With CI:

  > Run `pnpm format` to auto-fix formatting, then `pnpm lint`. Every change
  > must pass the gates named in the `quality-gates` skill before it is
  > complete. CI runs these checks automatically.

  Without CI (the repository has no CI workflow that runs the gates):

  > Run `pnpm format` to auto-fix formatting, then `pnpm lint`. Every change
  > must pass the gates named in the `quality-gates` skill before it is
  > complete. The gates run locally because this repository has no CI workflow
  > that runs them.

- `## Contributing`: the canonical sentence for the repository's visibility,
  exactly. Private repositories:

  > This is a private `altitude-travel` organisation repository. Changes are
  > made through pull requests against `main`, following the repository pull
  > request template and linking the related Basecamp card.

  The one public repository (the organisation `.github` defaults repository):

  > This is a public `altitude-travel` organisation repository. Changes are made
  > through pull requests against `main`, following the repository pull request
  > template and linking the related Basecamp card.

- `## Documentation`: the canonical pointer sentence first, verbatim, then any
  repo-specific documentation entries may follow:

  > Agent-facing docs live in `AGENTS.md` and the `.agents/` tree, with the
  > organisation-level standards in `AGENTS.base.md`.

- `## Licence`: the canonical sentence, exactly. Every organisation repository
  carries it, including the public one, because the LICENSE terms are
  proprietary even where the code is visible:

  > This repository is proprietary to the `altitude-travel` organisation. See
  > [LICENSE](LICENSE) for the full terms.

## Repo-specific sections

`## About this repository`, `## Layout`, `## Tooling`, `## Commands`,
`## Conventions`, `## Open topics` in `AGENTS.md`, and the overview,
`## Features`, `## Installation`, `## Usage`, and `## Repository layout` in
`README.md` are repo-specific.

## References

- `documentation`: the org skill covering both schemas.
- `policy-sync-mechanics`: what the normalisation automation deploys and how to
  read a deployment PR.
- `quality-gates`: the gate list the canonical gate sentences defer to.
