---
name: git-safety
description: Per-occasion permission for state-altering git operations, commit message and attribution rules, and the branch naming convention.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: git-safety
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

# Git Safety, Commits, and Branches

## When to Use

Use this skill when:

- Always: git safety applies before any git operation and any commit message.
- Apply before any git operation and before writing any commit message or branch
  name.

## Rules

### 1. Per-occasion permission

NEVER run any git operation that alters history or state without explicit
per-occasion permission from the user. This includes `git add`, `git commit`,
`git push`, `git reset`, `git rebase`, `git merge`, `git checkout` (when it
discards changes), `git restore`, `git stash`, `git cherry-pick`, `git revert`,
`git tag`, and `git branch -D`. Prior approval does not carry forward.

- NEVER amend published commits.
- NEVER skip hooks (`--no-verify`).
- NEVER force push to `main`.

After any permitted push, the agent does not watch, poll, wait for, or check CI
results, and does not merge. Reviewing CI and merging are the human's. The agent
reports the push and stops.

### 2. Non-destructive changes

Do not delete files, remove code, or make destructive changes without explicit
permission. Investigate before overwriting.

### 3. Workflows

Do not modify GitHub Actions workflows without explicit permission. If a CI/CD
fix is needed, propose the change and wait for approval.

### 4. Commit messages

Commit messages follow the conventional commit style (`feat:`, `fix:`, `chore:`,
`ci:`, etc.). Emoji prefixes are NOT used for human-authored commits. They only
appear on automated Dependabot commits.

Commits whose subject git itself writes are exempt from the conventional commit
style and use git's default message. This covers merge commits from `git merge`
and revert commits from `git revert`. A git-generated subject is git's own
record of the operation, not a change description.

### 5. Attribution

Agents MUST NOT add `Co-authored-by` trailers or any other attribution that
certifies the work on the agent's behalf. Only humans can legally certify a
contribution. When asked to commit, the agent ensures the human grants explicit
permission for the sign-off first, then commits with `--signoff` so the human
takes responsibility for the contribution in full. A `Signed-off-by` trailer is
the human's Developer Certificate of Origin, documented at
[AI Coding Assistants - The Linux Kernel documentation](https://docs.kernel.org/process/coding-assistants.html).
The sign-off is always the human's, never the agent's, because the trailer is
stamped with the committer's git identity, so the committer identity must
describe the human, and the agent declines the sign-off wherever it does not.
Where the user explicitly asks for AI attribution, use an `Assisted-by: LLM`
trailer in the message body. The default is no trailer at all.

### 6. Branches

Branches follow the conventional-commit type prefixes:
`feat/<short-description>`, `fix/<short-description>`,
`chore/<short-description>`, `ci/<short-description>`, etc., all kebab-case,
lowercase, with no ticket IDs. This is an org-wide convention.
Repository-specific branch naming schemes MUST NOT conflict with it. Automated
branches (`automation/normalisation-`, `pullfrog/`) are exempt.

## References

- `pull-requests`: branch and PR conventions connect here.
- `planning`: plan approval precedes any state-altering operation.
