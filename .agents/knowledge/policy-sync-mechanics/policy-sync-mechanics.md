---
context: search-only
createdAt: 1797302714
id: policy-sync-mechanics
kind: note
summary: What the normalisation automation deploys to every repository, how stale and removed files are handled, and how to read a deployment pull request.
tags: policies, automation, normalisation
title: Policy sync mechanics
updatedAt: 1797302714
---

<!--
  Centrally managed file:
  This file is centrally managed by the altitude-travel/github-policies
  repository and will be overwritten on every policy sync. Do not edit it
  here. Propose changes in github-policies instead.
-->

# Policy sync mechanics

## What a sync deploys

The `normalise-repos.sh` script in the `github-policies` repository applies the
organisation policy to every repository:

- Settings via `gh repo edit` and the REST API.
- Branch protection on `main` via the protection API.
- Files listed in `policy.json` (`defaults.files` plus per-repo
  `overrides.files`), copied from `templates/` to the mapped path.
- Labels from `policy.json`, created or updated only when they differ.
- Removed files listed in `defaults.removed_files` (merged with overrides) are
  deleted from repositories that still carry them.

## Stale file handling

After upserts, the sync walks the receiving repository's file tree and deletes
files whose full path matches a managed path case-insensitively but not exactly.
This catches case-only renames such as `DEPENDABOT.yml` without flagging
unrelated files that share a basename such as `action.yml`. Files inside
`templates/` of the `github-policies` repository itself are exempt from this
sweep and from the removed-files sweep. Both exemptions are implemented in
`apply_files` in `scripts/normalise-repos.sh`, which skips paths starting with
`templates/` when the target repository is `github-policies`.

## Commits and pull requests

All file upserts and deletions for one repository land in a single atomic commit
(one Git tree) pushed to an `automation/normalisation-` branch, and a pull
request is opened against `main` whenever anything changed. Shell scripts deploy
with executable mode, symlink templates with symlink mode, and everything else
with regular file mode. The PR body opens with the automated deployment caveat
and lists the static managed-file set. That list lives in
`create_normalisation_pr` in `scripts/normalise-repos.sh` and must be updated
whenever the deployment manifest in `policy.json` changes. Check the Files
Changed tab for what any given PR actually changes.

## When syncs run

- On push to `main` in `github-policies` when `policy.json`, `templates/`, or
  `scripts/` change (`on-push-config.yml`).
- When a repository is created in the organisation (`on-repo-created.yml`).
- On manual dispatch of either workflow.

## References

- `managed-files`: the notice and the rules for deployed files.
- `organisation-reference`: where the org and Basecamp references live.
