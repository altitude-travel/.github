---
name: language
description: British English in all text, and the prose style rules for everything an agent writes.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: language
  dotagents/kind: skill
  dotagents/source: local
  dotagents/updatedAt: 1797863578
---

<!--
  Centrally managed file:
  This file is centrally managed by the altitude-travel/github-policies
  repository and will be overwritten on every policy sync. Do not edit it
  here. Propose changes in github-policies instead.
-->

# Language and Prose Style

## When to Use

Use this skill when:

- Always: language rules apply to every piece of text an agent writes.
- Writing or reviewing code, comments, documentation, variable names, error
  messages, commit messages, pull request descriptions, or review comments.

## Rules

### 1. British English

All text MUST use British English spellings and terminology. This covers code
such as variable, function, and class names, plus comments, documentation, error
messages, logs, and commit messages. Common mappings are `organisation` not
`organization`, `normalise` not `normalize`, `colour` not `color`, `behaviour`
not `behavior`, `licence` not `license`, and `centre` not `center`.

Standard filenames fixed by platform convention (for example `LICENSE`,
`README.md`, `Dockerfile`, `CONTRIBUTING.md`) keep their conventional names.
Proper nouns such as person names, organisation names, and product names are not
spellings and must never be corrected into a different casing or spelling.

### 1a. Punctuation

Every prose or comment line ends with a full stop and starts with a capital
letter. This covers list items, numbered points, tree `#` comments inside layout
fences, comments inside fenced code examples, docblock tag values such as
`@brief ...`, and frontmatter prose values such as `description` and `summary`.
A line that opens with a backticked code token, or whose first token after a
list marker is backticked (for example a reference bullet of the form
``- `id`: one-line reason.``), is not subject to the capital-letter rule,
because the token is an identifier rather than a word. Lines of executable code,
machine-readable structure (for example JSON or YAML keys, symlinks, or table
cell syntax), URLs, and bare path tokens are not prose and take no full stop.
Frontmatter values are parsed as `key: value` pairs, not full YAML, so they must
not contain unquoted colons.

No em dashes, en dashes, or hyphens used as dashes appear in prose. Use a full
stop, a comma, or parentheses instead. A semicolon never joins two independent
clauses, and a colon never appears mid-sentence. Frontmatter keys, tree
comments, and list lead-ins are the only permitted colon sites.

### 2. Prose style

All text an agent writes must read as plain human prose. When one sentence will
not carry the thought, write two.

Documentation is written for its reader, so human-facing files describe the
repository and the work, and instructions aimed at agents live only in the agent
files. `AGENTS.base.md` and the `.agents/` tree hold the organisation-wide
standards and are deployed centrally. Each repository's `AGENTS.md` is
repo-owned and adds only repository-specific rules on top. Documentation
describes the present, never its own history, because git already records the
history. README and AGENTS files carry no changelog sections.

### 3. Code tokens and versions in prose

Tool, command, file, and directory names in prose are written in backticks.
Commands are written exactly as executed, for example `shellcheck`, `pnpm exec`,
or `pnpm lint`. Product and project names keep their official styling, for
example `ShellCheck`, `Prettier`, or `Biome`. Both forms are valid in their own
context. Version pins never appear in doc prose. Versions live in the
machine-readable files such as `package.json`, and doc prose points at those
fields instead.

## References

- `documentation`: which files are human-facing and which are agent-facing.
