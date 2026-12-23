# Agent Guide - .github

## About this repository

This is the special `.github` repository for the `altitude-travel` GitHub
organisation. GitHub renders `profile/README.md` as the public organisation
profile on `github.com/altitude-travel`, and GitHub sources organisation-wide
default community health files from this repository's `.github/` directory. This
repository contains no application code, infrastructure, or automation.

## Layout

```
./                              # Repository root.
├── .agents/                    # Agent configuration (DotAgents protocol, deployed org layer).
├── .git/                       # Git internals.
├── .github/                    # Organisation-wide default community health files and workflows.
├── node_modules/               # Installed dependencies, gitignored.
├── profile/                    # Public organisation profile rendered on the org page.
├── scripts/                    # Format and lint shell scripts.
├── .gitattributes              # Git attributes (centrally managed).
├── .gitignore                  # Git ignore rules.
├── .prettierignore             # Prettier scope bounds (centrally managed).
├── AGENTS.base.md              # Org standards manifest (centrally managed).
├── AGENTS.md                   # This file.
├── biome.base.json             # Shared Biome base config (centrally managed).
├── biome.json                  # Repo Biome config extending the base.
├── CLAUDE.md                   # Symlink to AGENTS.md (centrally managed).
├── LICENSE                     # Proprietary licence (centrally managed).
├── package.json                # Pnpm manifest and scripts.
├── pnpm-lock.yaml              # Pnpm lockfile.
└── pnpm-workspace.yaml         # Pnpm workspace settings.
```

## Commands

| Command       | Purpose                                        |
| ------------- | ---------------------------------------------- |
| `pnpm format` | Formats the codebase with the configured tools |
| `pnpm lint`   | Lints the codebase with the configured checks  |

Every change must pass the gates named in the `quality-gates` skill before it is
complete.

## Standards

The rules in this file and in `.agents/` are authoritative. Change them
deliberately, in those files. The organisation-level standards live in
`AGENTS.base.md`. Deployed organisation files change only via pull requests in
the `github-policies` repository.

## Tooling

Formatting and linting run through `Prettier` for the file types `Biome` does
not cover, `Biome` as the main formatter and linter for everything it covers,
and `shfmt` with `ShellCheck` for shell scripts.

## Conventions

The organisation-wide default files under `.github/` and the public profile at
`profile/README.md` are public-facing. Never add repository names, internal
architecture, stack specifics, or other implementation details to them, and
reference only what is already publicly known via
[altitude.chat](https://altitude.chat). Content here must match the voice
already established in the profile README, use British English, and stay
concise.

Changes to organisation standards are made only by humans, via pull requests in
the `github-policies` repository.

## CI/CD and releases

This repository has no CI or CD workflows of its own. Dependabot is configured
org-wide and runs monthly. There is no release process.

## Guardrails

- Plan first and get explicit approval before making changes, and pass the gates
  named in the `quality-gates` skill.
- Public-facing content never lists individual repositories or links to internal
  repositories.
- Minimal changes only. Match the style and tone of the existing profile
  content, and never include emojis unless explicitly requested.

## References

### Organisation level

- `AGENTS.base.md`: the organisation-wide agent standards, deployed by
  `github-policies`.
- `.agents/agents.md`: the agent protocol entry point.
- `.agents/knowledge/organisation-reference/`: the org-wide reference notes.

### Repository level

- `.agents/knowledge/`: the organisation reference notes deployed here.
- `profile/README.md`: the public organisation profile.

## Open topics

These are documented so agents do not mistake them for regressions introduced by
their own changes. Fixing any of them is a separate task, not a drive-by change.
Both belong to `github-policies`, which deploys the files they concern.

- The reference-bullet example in `.agents/skills/documentation/SKILL.md` is
  fenced in single backticks, so the inner ticks end the code span early and the
  example renders broken. The `language` skill carries the working
  double-backtick form.
- No deployed file exempts this organisation-profile-only repository from the
  README schema, so the public-repository `## Contributing` and `## Licence`
  sentences in the `doc-canonical-sections` note have no carrier file here, and
  agents could read the schema as licence to reshape `profile/README.md` into a
  nine-section README.
