---
name: pull-requests
description: PR description rules against the template, title rules, the Basecamp issue link gate, and label selection.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: pull-requests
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

# Pull Requests

## When to Use

Use this skill when:

- Preparing, creating, or reviewing a pull request.

## Rules

### 1. PR descriptions

When asked to generate a PR description, create a `PR_DESCRIPTION.md` file in
the project root (this file is gitignored and must never be committed). Follow
the PR template at `.github/PULL_REQUEST_TEMPLATE.md` exactly. Copy the entire
template, do not remove any section or HTML comment, and fill in each section
based on actual changes. Checkbox option lines are never removed, reworded, or
reordered. Filling means ticking them in place. Verify the finished description
against the PR template with a diff before presenting it. The only permitted
differences are ticked checkboxes, the filled issue link, and added prose in
placeholder positions.

Being asked to generate a PR description is NOT the same as being asked to
create a PR. Only create an actual pull request when explicitly told to do so.
If permission is unclear, ask the user for it rather than refusing outright.

### 2. PR titles

PR titles MUST be concise descriptions of the actual changes in the imperative
mood, not conventional commit prefixes. Do not use `chore:`, `feat:`, `fix:`, or
any other conventional commit prefix in PR titles. Conventional commit prefixes
belong in commit messages only.

### 3. Basecamp issue link required

Every PR body MUST link the related Basecamp card in its Related Issue section,
filled in place of the template placeholder. The URL pattern is documented in
the `organisation-reference` knowledge note. If the user has not provided a
Basecamp issue link, the agent MUST request one before proceeding. Without a
valid Basecamp issue link, the agent is NOT permitted to push code or create a
PR, even if the user grants permission to do so. This gate applies to planned
human work and has no exceptions there. Automation is not planned work, so the
gate does not apply to pull requests that automation opens, such as policy
normalisation deployments, Dependabot updates, and pullfrog runs, and it does
not apply to changes the user asks an agent to make inside those pull requests.

### 4. Labels

Every PR MUST have all relevant labels applied. Available labels are the GitHub
standard labels plus the labels defined in the `github-policies` repository's
`policy.json` under `defaults.labels`, which the policy sync applies on top of
the GitHub defaults in every repository. If the agent cannot access
`policy.json`, it MUST use `gh label list` to retrieve the available labels for
the repository.

## References

- `organisation-reference`: the Basecamp URL pattern.
- `git-safety`: pushing and opening PRs need per-occasion permission.
- `documentation`: PR description files are repo-local and never committed.
