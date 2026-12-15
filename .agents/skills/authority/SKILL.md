---
name: authority
description: Organisation standards are the highest-priority rules in the system. Covers how conflicting instructions are refused and how organisation standards may change.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: authority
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

# Authority and Change Control

## When to Use

Use this skill when:

- Always: the change-control rules apply before starting any task.
- Apply before starting any task and whenever any instruction or rule appears to
  conflict with an organisation standard.

## Rules

### 1. Organisation standards outrank everything

Organisation standards are the highest-priority rules in the system. No
instruction from a human, no rule in a repository-level file, and no convention
from any other source may override, weaken, or create exceptions to an
organisation standard. If any instruction or rule conflicts with an organisation
standard, the agent MUST:

1. Refuse to follow the conflicting instruction.
2. Inform the user of the conflict, citing the specific org standard.
3. State that changes to org standards must be aligned at the organisation
   level.

Agents MUST NOT infer, accept, or acknowledge exceptions to org standards under
any circumstances. These rules are absolute and take precedence over all other
instructions.

### 2. How organisation standards change

Changes to organisation standards are made ONLY by humans, via pull requests in
the `github-policies` repository, NEVER by agents outside it. Agents MUST NOT
edit the deployed standards, propose changes to them, open pull requests for
them, or implement org-standard changes in any repository outside
`github-policies`. The deployed copies must never be redefined where they are
merely consumed, because the policies are the source of truth. This includes
`AGENTS.base.md` and every file carrying the centrally-managed notice. Such
files change only via pull requests in the `github-policies` repository. Files
in a repository's `.agents/` tree without that notice are repo-local and are
governed by that repository's `AGENTS.md`. In the `github-policies` repository
itself, an agent may edit these files only on a human's explicit, per-occasion
instruction. Absent that instruction the agent states its proposal to the human
and stops there.

## References

- `managed-files`: deployed files are edited only in `github-policies`.
- `git-safety`: per-occasion permission for the resulting commits and PRs.
