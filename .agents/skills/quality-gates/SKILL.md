---
name: quality-gates
description: The gates every change must pass, the ban on weakening gates, and the obligation to fix pre-existing issues that would break pipelines.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: quality-gates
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

# Quality Gates and Obligation to Fix

## When to Use

Use this skill when:

- Always: the gates apply before any change is declared complete.
- Apply before declaring any change complete.

## Rules

### 1. Quality gates

Every change must pass before being considered complete:

- `pnpm format`: formatting.
- `pnpm lint`: linting.
- `pnpm build`: building (where applicable).
- `pnpm test`: testing (where applicable).

Never disable or skip tests, lint rules, or type checks to make a change pass.
Fix the code, not the gate.

### 2. Obligation to fix

The obligation to fix pre-existing issues that would break CI, CD, or
post-deployment is owned by `fix-as-you-go` and applies in full here. A gate
failure, whoever introduced it, is fixed in the code, never by weakening the
gate.

## References

- `fix-as-you-go`: the obligation to fix pre-existing breakage.
- `testing`: tests are a gate, not an afterthought.
- `formatting-linting`: the format and lint steps of the gate.
- `documentation`: keep docs in step when fixing gate failures.
