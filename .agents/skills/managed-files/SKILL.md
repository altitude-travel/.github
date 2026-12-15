---
name: managed-files
description: Which files are deployed by github-policies, the managed-file notice they carry, and how to raise findings about managed content.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: managed-files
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

# Centrally Managed Files

## When to Use

Use this skill when:

- You encounter a file deployed by the `github-policies` repository, before
  editing it or opening a pull request that touches it.

## Rules

### 1. What is managed

Some repository files are deployed by the `github-policies` repository. For
example `CLAUDE.md`, `AGENTS.base.md`, the deployed subset of `.agents/`,
`biome.base.json`, `LICENSE`, the PR and issue templates, and the
policy-deployed workflows. Every deployed file is centrally managed, whatever it
carries. Never edit, override, or extend a deployed file. Propose changes in the
`github-policies` repository instead. Agents MUST NOT propose or implement such
changes themselves. Organisation-level changes are made only by humans in
`github-policies`.

Note that `.agents/` is only partly centrally managed. The org layer deployed
from `github-policies` (the skills and knowledge notes listed in its
`policy.json`) lives alongside repo-owned additions such as the repository's own
`repo-overview` note and repo-specific skills. Only the deployed subset is
centrally managed.

### 2. The managed-file notice

Every comment-capable managed file opens with the centrally-managed notice,
immediately after the shebang where one exists. Shell, YAML, and similar files
use this `#` comment block:

```
# Centrally managed file:
# This file is centrally managed by the altitude-travel/github-policies
# repository and will be overwritten on every policy sync. Do not edit it
# here. Propose changes in github-policies instead.
```

Markdown files use this exact HTML comment block:

```
<!--
  Centrally managed file:
  This file is centrally managed by the altitude-travel/github-policies
  repository and will be overwritten on every policy sync. Do not edit it
  here. Propose changes in github-policies instead.
-->
```

Skill files under `.agents/skills/` put their YAML frontmatter first and the
HTML notice immediately after it.

Known exemptions where the format cannot support a comment. They are listed in
the `NOTICE_EXEMPT` array in `tests/normalise-repos/template-notices.bats`:

- `biome.base.json` because JSON has no comment syntax and `Biome` rejects
  unknown keys when loading configuration.
- `LICENSE` because the legal text must not be altered.
- `CLAUDE.md` because a symlink cannot carry a notice and its target exists only
  in the receiving repositories.

### 3. Template tokens

Template placeholders use named tokens (for example `<repo-name>`, `<semver>`)
so every fill position is self-describing and greppable across repositories. In
Markdown link destinations the token appears bare (for example
`basecamp-card-url`), because angle brackets do not survive the Markdown
formatter. Fill the URL in their place to form a proper link.

### 4. Policy deployment pull requests

Automated policy deployment pull requests (opened by the normalisation
automation on `automation/normalisation-` branches) are pre-approved at the
organisation level in the `github-policies` repository. Review agents may read
the diff and raise observations as review comments for humans to act on, but
must not reject the pull request, request changes over managed-file content, or
attempt to fix a finding inside the deployment. Follow-up topics belong to
humans.

Every comment a review agent leaves on a policy deployment states what it
observed, where it lives (file and line), and which repository or template owns
the fix. A finding inside managed-file content is raised in the
`github-policies` repository, never patched in the receiving repository. See the
`policy-sync-mechanics` knowledge note for how deployments are produced.

### 5. Formatter deployments and the reformat trail

A policy deployment carries the managed files and their own reformats only. It
cannot run a receiving repository's toolchain. When a deployed formatter config
changes canonical output, each receiving repository completes the reformat trail
for its own files and lands the companion toolchain bump in follow-up commits on
the normalisation branch.

## References

- `code-philosophy`: the managed notice is a deliberate comment exception to the
  general source-comment rule.
- `policy-sync-mechanics`: how the sync deploys files.
- `documentation`: documentation standards for repo-owned files.
- `authority`: org standards change only via humans in github-policies.
