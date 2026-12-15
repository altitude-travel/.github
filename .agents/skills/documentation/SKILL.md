---
name: documentation
description: Documentation must never lag behind code, and every repository's AGENTS.md and README.md follow fixed section schemas.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: documentation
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

# Documentation Standards and Maintenance

## When to Use

Use this skill when:

- Writing, editing, or reviewing documentation, `README.md`, or any agent-facing
  file.

## Rules

### 1. Maintenance

Always update documentation, configuration files, environment files, and related
files as you go. Documentation must never be out of date. If a change affects
`README.md`, `AGENTS.md`, the organisation standards (via `github-policies`,
humans only), `.env.example`, configuration files, or any other documentation,
update them in the same change. Clean as you go. Take ownership of every file
you touch.

If formatting, linting, or other tooling fixes issues in files you did not
originally author, do not revert those fixes. CI would break again. Accept
responsibility for the state of the codebase after your changes, not just the
lines you intended to change.

### 2. AGENTS.md structure

Every repository's `AGENTS.md` has exactly these sections, always present, in
this order:

1. `# Agent Guide - <repo>` (a hyphen, not an em dash) with a one-paragraph
   repository intro.
2. `## About this repository`: what the repo is and its purpose only.
3. `## Layout`: a fenced tree of the real top-level entries, each line with a
   column-aligned `#` comment, folders first then files, root line on top.
4. `## Commands`: a table of every user-defined script in `package.json`, exact
   match, followed by the gate sentence naming the actual gate commands.
5. `## Standards`: one precedence paragraph, worded identically in every
   repository. The canonical sentence is a plain paragraph in each repo's
   `AGENTS.md`. When a skill or note quotes it, it is rendered in a blockquote
   as quotation markup:

   > The rules in this file and in `.agents/` are authoritative. Change them
   > deliberately, in those files.

   In an organisation with a deployed org-level manifest, exactly one further
   sentence may follow, identically in every org repository, naming the manifest
   file and stating that deployed files change only via pull requests in the
   policies repository.
6. `## Tooling`: plain sentences naming the repository's main tooling in
   backticks, with no versions. Never enumerate every tool, so consuming agents
   do not read the list as an allowlist. Ecosystem-specific tools are owned by
   the relevant skills and scripts.
7. `## Conventions`: repo-unique rules that a domain expert would not assume.
8. `## CI/CD and releases`: triggers, what CD does, one-line Dependabot.
9. `## Guardrails`: repo-specific hard rules only.
10. `## Pointers`: `.agents/agents.md`, `.agents/knowledge/repo-overview/`,
    further knowledge notes, and `README.md` when it exists.
11. `## Open topics`: always present. `- None.` when empty.

### 3. README structure

Every repository's root `README.md` is written for a human visitor and has
exactly these nine sections, always present, in this order:

1. `# <Project name>` with an overview paragraph (what the repository is, why it
   exists, and who it is for).
2. `## Features`: a short bullet list of the main capabilities.
3. `## Installation`: how to install or set up, as commands.
4. `## Usage`: how to run or use the project, as commands plus a worked example.
5. `## Repository layout`: a fenced tree of the tracked top-level entries with
   column-aligned `#` comments.
6. `## Development`: a table of every script in `package.json`, a sentence
   describing the usual flow, the gate sentence, and a pointer that CI runs
   these automatically.
7. `## Contributing`: how to contribute, or an explicit line that the repository
   is personal and not taking contributions.
8. `## Documentation`: links to deeper docs, plus a pointer that `AGENTS.md` and
   `.agents/` are the agent-facing docs.
9. `## Licence`: the licence terms in one sentence plus a link to the LICENSE
   file.

The README never restates facts that live in machine-readable files. Versions,
dependency lists, CI triggers, action versions, and lockfile rules live in
`package.json`, workflow files, lockfiles, and Dependabot config. No version
pins appear in README prose.

### 4. Self-sufficiency and cross-references

Repository docs must stand alone for outside contributors. Never reference any
repository owner's personal global skills from `AGENTS.md`, `README.md`, or the
`.agents/` tree.

Cross-references follow one direction. Deployed organisation files (those listed
in the `github-policies` `policy.json` manifest, such as `AGENTS.base.md` and
the deployed subset of `.agents/`) may reference only other deployed
organisation files, by path or by sibling skill or note ID. Repo-local files may
point at deployed files, but deployed files must never point at repo-local ones.
The organisation-level `.agents/` layer deployed by `github-policies` is the
cross-repo rules layer for this organisation.

Every skill and note ends with a `## References` section. Sibling skills and
knowledge notes are listed in bulleted form exactly as a bullet reading
`- `id`: one-line reason.` (a colon after the backticked ID, no parentheses).
External links use `- [name](url)`. Each `## When to Use` section carries a
lead-in line `Use this skill when:` followed by a bulleted list of the
situations that trigger the skill. A skill that is always loaded adds a first
bullet reading `- Always: <reason>.` so the skill self-declares and stays
aligned with the always-loaded preload lists in `AGENTS.base.md`. When a skill
is added to or removed from a preload list, its `## When to Use` is amended in
the same change. Frontmatter values never contain backticks, because renderers
show them as literal tick characters there. Each bullet states one point. A
self-sufficient second sentence becomes its own bullet or sub-bullet.

Skill files follow both the Agent Skills standard (agentskills.io) and the
DotAgents protocol: the entry file is exactly `SKILL.md`, the top-level
frontmatter satisfies agentskills.io (`name` is lowercase kebab-case matching
the directory name, so every harness that parses `.agents/skills/` discovers the
skill), and the DotAgents protocol keys (`kind`, `id`, `source`, `createdAt`,
`updatedAt`) are carried under `metadata.dotagents/*`, the extension point
agentskills.io reserves for other clients.

### 5. Known issues

When `## Open topics` records a pre-existing problem, it opens with a statement
that these are documented so agents do not mistake them for regressions
introduced by their own changes, and that fixing any of them is a separate task,
not a drive-by change. That boundary, and the obligation to fix anything that
does break a gate or pipeline, are owned by `fix-as-you-go`.

## References

- `language`: British English and prose style in all documentation.
- `managed-files`: which files are centrally managed.
- `ci-cd`: the CI pointer wording in Development sections.
- `fix-as-you-go`: docs never lag and the Open topics boundary.
- [The .agents Protocol](https://dotagents.app/concepts/dot-agents-protocol/)
- [Agent Skills specification](https://agentskills.io/specification)
