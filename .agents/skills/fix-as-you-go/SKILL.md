---
name: fix-as-you-go
description: The single home for the obligation to fix pre-existing issues that break gates or pipelines, the boundary for recording non-breaking leftovers, and the docs-never-lag rule with doc fixes as their own commit.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: fix-as-you-go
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

# Fix As You Go

## When to Use

Use this skill when:

- Always: the obligation to fix breakage applies whenever work touches gated
  code or docs.
- Apply whenever work touches code, scripts, documentation, or configuration
  that the quality gates or CI cover.

## Rules

### 1. Obligation to fix breakage

If the agent encounters a pre-existing issue (one not caused by the current
changes) that will affect CI, CD, other workflows, or cause problems
post-deployment, the agent MUST fix it. This is NOT optional. The agent must not
ignore, skip, or defer such issues regardless of whether they were introduced by
the agent's own changes. A broken pipeline or a post-deployment failure is the
agent's responsibility if the agent is aware of it. The obligation covers lint
findings at warning level or above, failing tests, and broken workflows, and it
applies whether or not the issue is new.

### 2. Boundary for non-breaking leftovers

A pre-existing problem that breaks no gate, pipeline, or deployment is recorded
in `## Open topics` of `AGENTS.md`, opened by a statement that these are
documented so agents do not mistake them for regressions from their own changes.
Fixing such a problem is a separate task with its own plan and permission, never
a drive-by change folded into unrelated work.

### 3. Docs never lag

Whenever a change makes a claim in `AGENTS.md`, `README.md`, or the `.agents/`
tree stale, the documentation fix belongs to the same task. A documentation fix
is committed as its own commit, never folded into a code commit.

## References

- `quality-gates`: the gates this obligation protects.
- `documentation`: the `AGENTS.md` and `README.md` schemas and Open topics.
- `planning`: a recorded leftover still needs its own approved plan.
