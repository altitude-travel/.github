---
name: ci-cd
description: CI and CD workflow conventions, the CD flow standard, and the action pinning rule.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: ci-cd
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

# CI/CD Conventions

## When to Use

Use this skill when:

- Working with GitHub Actions workflows, CI/CD configuration, or deployment
  pipelines.

## Rules

### 1. The CI/CD relationship

CI is CD minus the deploy step. Apart from the deploy step itself, and from PR
preview flows in the repositories that support them, the two pipelines are
identical. They use the same jobs, steps, secrets, build arguments, target
stages, and environment. The PR preview workflows are the only CD-side flow that
CI does not mirror. In repositories with PR previews, each preview lives at
`https://{repo}-pr-{N}.{DOMAIN}`, where `{repo}` is the repository name, `{N}`
is the pull request number, and `{DOMAIN}` is the org-level `DOMAIN` variable.

### 2. Workflow conventions

- CI lives in `continuous-integration.yml`, triggers on all pull requests (no
  branch filter) and `workflow_dispatch`, and runs a `check` job (lint, then
  build, then test, each with `--if-present`) plus an optional `docker` job that
  validates container health through the `docker-health-check` composite action
  against the health endpoint.
  - Repos without build, test, or deployment targets may legitimately have
    smaller `check` jobs.
  - A `dependabot-lint` job runs the lint step for Dependabot-authored pull
    requests.
- CD lives in `continuous-delivery.yml`, triggers on push to `main` and
  `workflow_dispatch`, and exists only in repositories with a deployment.
- CI concurrency uses `cancel-in-progress: true` to supersede stale PR builds.
- CD concurrency uses `cancel-in-progress: false` to prevent partial
  deployments.
- All `pnpm run` calls in CI use `--if-present` so repositories without a given
  script silently skip it.
- `actions/setup-node` always uses `node-version-file: package.json`.
  - Never hardcode `node-version`.
  - `pnpm/action-setup` reads the `packageManager` field.
- Docker platform is `linux/amd64` only, because the production server is
  x86_64.
- Docker cache is `type=gha`, `mode=max`.
- Sensitive build values use Docker BuildKit `secrets:`, never `build-args`, so
  they are not embedded in image layers.
- The lint script automatically enables GitHub PR annotations when `CI=true`.
  - Locally only the default console reporter is used.
- All services expose `/api/v1/health`, returning a JSON object with a `status`
  of `ok` and a `timestamp` in ISO 8601 UTC form from
  `new Date().toISOString()`.
  - The endpoint is served as `application/json` and is used by the
    `docker-health-check` composite action and Docker `HEALTHCHECK` directives.
- CI validates the production build.
  - Docker builds in CI use the same secrets, build-args, and target stages as
    CD, because the organisation's GitHub secrets and variables are available to
    all workflows.
  - Do not use placeholder values, skip stages, or omit secrets in CI to work
    around build failures.
  - The CI docker-health-check `.env` must be identical to the CD environment
    job `.env`.
- Do not make ad-hoc one-off fixes to CI/CD, tooling, or conventions in
  individual repositories.
  - Apply org-wide standards identically across all repositories.
  - If a fix is needed, apply it to all repositories together and record the
    decision in the organisation standards via the `github-policies` repository
    (by a human).
- All GitHub secrets and variables are created at the organisation level only,
  never at the repository level.
  - Workflows reference them as `secrets.*` and `vars.*`.

### 3. Minimal skeletons

A CI workflow looks like this:

```yaml
name: Continuous Integration

on:
  pull_request:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<major>
      - uses: pnpm/action-setup@<major>
      - uses: actions/setup-node@<major>
        with:
          node-version-file: package.json
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm run --if-present lint
      - run: pnpm run --if-present build
      - run: pnpm run --if-present test
```

Add a `docker` job alongside `check` when the repository builds containers. It
runs the `docker-health-check` composite action against the image.

A CD workflow reuses those same setup and gate steps and then adds the deploy:

```yaml
name: Continuous Delivery

on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: false

jobs:
  # ... identical setup and gate jobs as CI ...
  deploy:
    needs: check
    runs-on: ubuntu-latest
    environment: production
    steps:
      # build, push, and deploy with the same secrets and build-args as CI.
```

### 4. Action pinning

Every `uses:` reference in a workflow MUST pin to a moving major tag wherever
the upstream action repository maintains one. Fall back to the full semver tag
only where the upstream publishes plain version tags with no major tag. The
fixed list of such exceptions, with the reason for each, lives in the
`action-pin-exceptions` knowledge note. Consult it before pinning an action not
on the usual major-tag pattern. When Dependabot raises an action to a new major,
adopt the new major tag in the same change across every workflow that references
it. Never leave mixed majors for the same action across the organisation.
Pinning is a convention, not a version list. The actual moving tags live in the
workflow files themselves.

### 5. CD flow standard

A standard `continuous-delivery.yml` follows one of two shapes.

Container-based deployments (services running on the VPS) have a `changes` job
for path-filtered change detection, a `{domain}-push` job that builds and pushes
images to GHCR via `docker/setup-buildx-action` and `docker/build-push-action`
(tags `latest` plus `sha-{commit_sha}`, cache `type=gha` `mode=max`, platform
`linux/amd64`) optionally validating the image with the `docker-health-check`
composite action, a `{domain}-environment` job that writes the runtime `.env` to
the server using org-level secrets only, and a `{domain}-deploy` job that copies
files to the server with `appleboy/scp-action` and runs `docker compose up -d`
over SSH with `appleboy/ssh-action`.

Non-container deployments (for example application archives) run `format`, then
`build` and `test` in parallel, then an `archive`/`publish` job that produces
the deployable artifact and stores it as a workflow artifact.

In both shapes, deployments MUST be tracked as GitHub Deployments using the
`create-deployment` and `update-deployment` composite actions (org library,
deployed via policy overrides). A deployment is created with status
`in_progress` when the deploy starts and updated to `success` or `failure` when
it finishes. Deployments are superseded and deleted, never accumulated.
`create-deployment` creates the new deployment and then deletes the
environment's previous ones, so a failed create never leaves the environment
without a record. `update-deployment` with `delete: true` removes every
deployment of a retired environment (a closed pull request's preview).
Deployment jobs depend on a passing CI-equivalent gate (format, lint, build,
test), so CD never ships code that CI would reject.

## References

- `action-pin-exceptions`: actions with no moving major tag.
- `package-management`: workflows derive the toolchain from `package.json`.
- `docker`: image and network conventions.
- `environment-files`: the `.env` contract used by CI and CD.
