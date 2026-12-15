---
context: search-only
createdAt: 1797302714
id: action-pin-exceptions
kind: note
summary: Fixed list of GitHub Actions whose upstream publishes plain semver tags only, so they cannot use the moving major-tag pin style.
tags: github-actions, pinning, exceptions
title: Action pin exceptions for actions with no moving major tag
updatedAt: 1797302714
---

<!--
  Centrally managed file:
  This file is centrally managed by the altitude-travel/github-policies
  repository and will be overwritten on every policy sync. Do not edit it
  here. Propose changes in github-policies instead.
-->

# Action pin exceptions

The org-wide pin rule is described in the `ci-cd` skill. Every `uses:` reference
pins to the moving major tag (for example `@v7`) wherever the upstream action
repository maintains one. The entries below are the fixed exceptions, where the
upstream publishes plain semver tags (`x.y.z`) with no major tag, so a major-tag
pin would fail to resolve. For these, pin the full semver tag exactly.

| Action                  | Why no major tag exists                                                                         | Pin style     |
| ----------------------- | ----------------------------------------------------------------------------------------------- | ------------- |
| `bats-core/bats-action` | Upstream publishes plain `x.y.z` tags only, with no moving `vN` tag, so `@v4` fails to resolve. | full `@x.y.z` |

When an exception's upstream starts publishing moving major tags, remove the row
in the same change that re-pins the references to the major tag. When a new
action without a major tag enters the org, add a row here in the same change
that introduces its first workflow reference.

## References

- `ci-cd`: the pinning rule.
