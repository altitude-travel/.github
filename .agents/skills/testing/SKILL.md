---
name: testing
description: Mandatory red-green-refactor TDD, black-box testing, unit and E2E coverage, and fixtures and factories.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: testing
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

# Testing

## When to Use

Use this skill when:

- Writing, editing, or reviewing tests, or when planning any implementation.

## Rules

- Red-green-refactor TDD is mandatory.
  - All automated tests MUST follow the red-green-refactor cycle.
    - Write a failing test first (red), write the minimum implementation to make
      it pass (green), then refactor.
  - Tests MUST be included in the plan and written BEFORE any implementation
    code.
    - If the user has not already covered all test cases, the agent MUST
      identify and write the missing tests before implementing.
- Black-box testing is mandatory.
  - Always test input to output.
    - Never test internal implementation details.
    - Testing the middle couples tests to implementation, makes refactoring
      painful, produces false failures on valid changes, and gives false
      confidence that the internals work while the contract may be broken.
- Unit tests are required for all business logic.
  - Quality over quantity.
    - Test behaviour, not implementation details.
- E2E tests are required for core user flows.
  - Cover the critical paths that users depend on.
- Use proper test fixtures and factory functions.
  - No ad-hoc test data scattered across test files.

## References

- `planning`: tests are part of the plan before implementation.
- `quality-gates`: tests are a completion gate.
