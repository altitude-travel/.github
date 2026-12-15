---
name: docker
description: File naming, base image policy, multi-stage builds, runtime user, networking, image tags, and build cache for containerised services.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: docker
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

# Docker

## When to Use

Use this skill when:

- Working with Dockerfiles, Docker Compose files, or container configuration.

## Rules

- File naming is `Dockerfile` (production), `Dockerfile.dev` (development),
  `docker-compose.yml` (production), and `docker-compose.dev.yml` (development).
- The base image is the `node` image on the current maintained major line with
  the current stable Debian slim variant for `Node.js` services.
  - The exact tag is recorded per repository in its Dockerfile and reviewed
    deliberately.
- Multi-stage builds use `development`, then `builder`, then `runner`.
- Production images use `dumb-init` as the PID 1 entrypoint.
- Production images run as a `nodejs` user, not as root.
- All services join the `altitude-net` external Docker network.
- Image tags are `latest` plus `sha-{commit_sha}` on GHCR.
- The build cache is the GitHub Actions cache (`type=gha`, `mode=max`).
- Do not use `corepack` in containers.
  - Install `pnpm` globally as needed, using the `packageManager` field of
    `package.json` as the source of truth.

## References

- `ci-cd`: docker build, cache, and health-check conventions in pipelines.
- `package-management`: `pnpm` in containers, no `corepack` needed.
- `environment-files`: runtime `.env` values.
