---
context: search-only
createdAt: 1797302714
id: organisation-reference
kind: note
summary: Reference facts about the altitude-travel organisation, covering the GitHub org name, the Basecamp project and card URL pattern, org-level secrets and variables, and the label policy.
tags: organisation, reference, basecamp, secrets, labels
title: Organisation reference
updatedAt: 1797739645
---

<!--
  Centrally managed file:
  This file is centrally managed by the altitude-travel/github-policies
  repository and will be overwritten on every policy sync. Do not edit it
  here. Propose changes in github-policies instead.
-->

# Organisation reference

## GitHub

- The organisation is `altitude-travel`.
- Repositories are normalised by the `github-policies` repository.
- Only the organisation `.github` repository is public.
  - Every other repository is private.

## Basecamp

- Account: `6068767`.
- Project (bucket): `44294088` (Altitude Travel MLP).
- Card URL pattern:
  `https://3.basecamp.com/6068767/buckets/44294088/card_tables/cards/<card-id>`
- Tickets follow the organisation ticket standard defined in the `org-standards`
  repository.
  - Every PR for planned human work links its Basecamp card in the Related Issue
    section of the PR body, filled in place of the template placeholder as
    described in the `pull-requests` skill.

## Secrets and variables

All GitHub secrets and variables are created at the organisation level only,
never at the repository level. Workflows reference them as `secrets.*` and
`vars.*`.

## Labels

Every repository carries the GitHub standard labels plus the additional labels
defined in `policy.json` under `defaults.labels` in the `github-policies`
repository, which the policy sync applies on top of the GitHub defaults.

## Frontmatter key usage

The deployed `.agents/` tree follows the DotAgents protocol and, for skills, the
Agent Skills standard (agentskills.io) at the same time.

- Skills (`skills/<id>/SKILL.md`): top level carries the agentskills.io fields
  (`name`, `description`). The DotAgents protocol keys `kind`, `id`, `source`,
  `createdAt`, and `updatedAt` live under `metadata.dotagents/*`. The optional
  `filePath` key is omitted because it only applies to `source: imported` skills
  whose execution context is external. It becomes applicable if an imported
  skill is ever deployed. The optional agentskills.io fields `license`,
  `compatibility`, and `allowed-tools` are not used because internal org skills
  have no external licence, environment needs, or pre-approved tools.
- Knowledge notes (`knowledge/<slug>/<slug>.md`): all protocol keys are carried
  (`kind`, `id`, `title`, `context`, `createdAt`, `updatedAt`, `summary`,
  `tags`), sorted alphabetically. The optional `references` key is omitted
  because related material lives in each note's `## References` section.
- `agents.md`: carries `kind: agents`.

## References

- `pull-requests`: the Basecamp link gate and label selection.
- `policy-sync-mechanics`: how labels are applied by the sync.
