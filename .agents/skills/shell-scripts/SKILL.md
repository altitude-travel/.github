---
name: shell-scripts
description: The structure every shell script follows, including strict mode, documentation, formatting, and linting gates.
metadata:
  dotagents/createdAt: 1797302714
  dotagents/id: shell-scripts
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

# Shell Scripts

## When to Use

Use this skill when:

- Writing, editing, or reviewing any `*.sh` file or other shell script in the
  repository.

## Rules

### 1. Structure

- Shebang: `#!/usr/bin/env bash`.
- Strict mode: `set -euo pipefail`.
- Indentation: 2 spaces (`shfmt -i 2`).
  - Note `shfmt -i 0` means tabs.
- One `local` per line, never combined (`local a b`).
- Constants: `SCRIPT_DIRECTORY` and `ROOT_DIRECTORY` as separate `readonly`
  declarations.
  - `SCRIPT_DIRECTORY` resolves to an absolute path
    (`SCRIPT_DIRECTORY="$(cd "$(dirname "$0")" && pwd)"`) so every derived path
    is independent of the caller's working directory and of symlinked entry
    points, because scripts that persist derived paths (symlink targets, config
    references) break under relative resolution.
- Function syntax: `function name {` (not `name() {`).
- Logging: `print_error` (stderr) and `print_information` (stdout), sourced from
  `common.sh`.
  - Before it is sourced, the failure guard prints its own
    `printf "[ERROR]: %s\n"` line directly.
  - A script's error handling may print directly with `printf "[ERROR]: %s\n"`
    as well.
- Usage: every script includes `print_usage` with `-h`/`--help` support.
- Dependency checks: `command_exists` function for non-system tools.
- Plain `[ -f "$path" ]` tests for files, with no `file_exists` helper.
- Pure functions take arguments and do not reach for globals.
  - Helper functions may adjust shell options internally but restore the
    caller's state before returning.
- Entry point is `main "$@"` followed by `exit 0`.
- Unknown flags error with `print_error` and `print_usage`.
  - Non-flag arguments break out of the parsing loop.

### 2. No else clauses

The standard applies to every language in every repository. `else` and `elif`
branches are not used. A condition's negative outcome is a guard that terminates
the flow (`continue` inside loops, `return` inside functions, early `exit` in
scripts), and the happy path falls through. For example:

```bash
if [ ! -f "$CONFIG" ]; then
  print_error "Config not found: $CONFIG"
  return 1
fi

load_config "$CONFIG"
```

When a check's outcome is data (an error status to report, a fallback value, a
skipped optional step), the state is captured by an explicit statement, then a
guard acts on the captured state. Short-circuit operators (`||`, `&&`, `?:`)
never handle error flow or carry side effects as their alternative branch.
Assigning a captured exit status (`command || status="$?"`) is a pure value
assignment, not flow handling. For example:

```bash
local ignore_status=0

git check-ignore -q "$resolved" 2>/dev/null || ignore_status="$?"

if [ "$ignore_status" -eq 0 ]; then
  continue
fi

if [ "$ignore_status" -gt 1 ]; then
  print_error "Cannot determine the gitignore status, skipping: $script"
  continue
fi
```

The one sanctioned `else` is a defensive failure guard whose error branch exits
outright, because nothing can continue without it. For example:

```bash
if [ -s "$SCRIPT_DIRECTORY/common.sh" ]; then
  source "$SCRIPT_DIRECTORY/common.sh"
else
  printf "[ERROR]: The shared helper module is missing: %s\n" "$SCRIPT_DIRECTORY/common.sh" >&2
  exit 1
fi
```

### 3. Comments and doc blocks

Doc blocks are the expectation on every function. The convention per language
is:

- shell scripts use [shdoc](https://github.com/reconquest/shdoc).
- JavaScript and TypeScript use [JSDoc](https://jsdoc.app/).
- Swift uses Swift's doc-comment convention.

Other file types (YAML, Terraform HCL, configuration formats) carry no doc-block
convention. In shell scripts, comments outside doc blocks follow the general
source-comment rule in `code-philosophy` and the inline-comment rules below.

For shdoc, apply the tags in the standard order, with each tag group separated
from the next by one blank comment line (a lone `#`, because shdoc's parser ends
a doc block at a true blank line). The file header's `@name` and `@brief` lines
form one adjacent group. Repeated same-type tags stay together. Every
`@exitcode` entry is one line, with multi-line caveats living in the
`@description` block. An example of the full shape:

```bash
# @name example
# @brief One-line summary of the script.

# Displays the usage text.
#
# @example
#   print_usage
#
# @stdout The usage text on stdout.
#
# @exitcode 0 Always.
function print_usage {
  printf "Usage: %s [OPTIONS]\n" "$0"
}
```

Every sourced file is guarded by an `if` block testing it, with no `shellcheck`
suppression directives in source. A function without a doc block is remedied in
the same change.

Inline comments exist only where a specific line would otherwise be misleading.
For example a fork between two tools' interfaces (GNU date versus BSD date), a
token's scope limitation, or a caller's contract. A comment is absent whenever
the statement below it already carries the same information, the comment would
restate nearby documentation, or it narrates mechanics instead of explaining why
the code is what it is.

### 4. Quoting and file lists

Variables and command substitutions are always quoted when they expand into
arguments. File lists captured from helpers are expanded through arrays (via
`mapfile -t` and `"${files[@]}"`), never through re-splitting a string.

### 5. Lint and format gates

All scripts pass
`shellcheck -x --source-path="$HOME" --severity=warning --shell=bash` and
findings fail the gate. Suppression directives never appear in source. Source
paths outside a repository must be guarded. The only tolerated finding class is
info-level SC1091 from guarded sources whose paths are built from runtime
variables. Anything at warning level or above must always be fixed.

Under `set -euo pipefail`, never pipe a command into `grep -q`, `grep -m`, or
`grep -L`, because the exit code of those flags in a pipeline is subject to a
race (SC2337). Test that a stream is non-empty through process substitution
instead:

```bash
if ! grep -q . < <(find "$ROOT_DIRECTORY" -name '*.tf' -print -quit); then
  return 0
fi
```

Formatting is `shfmt -i 2 -l -w -s` for writing and `shfmt -i 2 -s -d` for
checking. `ShellCheck`'s `--shell=bash` flag is deliberate doctrine. Every shell
script in every repository must be a bash script, so the flag asserts that
contract outright and auto-detecting the shell per file is rejected.

### 6. Bash version and shared helpers

Minimum bash is the current maintained major. macOS runners need this enforced
at install time, because GitHub's macOS image ships an older system bash, so a
macOS CI job running these scripts must `brew install bash` first (the
`#!/usr/bin/env bash` resolution then finds the maintained version).

Scripts source the org-level `common.sh` for logging, command checks, and
shell-script discovery rather than redefining them. The module deploys to
`scripts/common.sh` at the repository root, and a script sources it as
`$ROOT_DIRECTORY/scripts/common.sh`, the same path from every script depth,
always behind the guard. A script whose directory layout separates the
repository root from a working directory keeps `ROOT_DIRECTORY` on the
repository root and gives the working directory its own constant, with a comment
above the constant recording the deviation and the reason.

### 7. Canonical outline

Section order matters, with helpers before `main` and no logic outside
functions:

```bash
#!/usr/bin/env bash

set -euo pipefail

SCRIPT_DIRECTORY="$(cd "$(dirname "$0")" && pwd)"
readonly SCRIPT_DIRECTORY
ROOT_DIRECTORY="$(dirname "$SCRIPT_DIRECTORY")"
readonly ROOT_DIRECTORY

# Scripts outside scripts/ spell the path $ROOT_DIRECTORY/scripts/common.sh.
if [ -s "$SCRIPT_DIRECTORY/common.sh" ]; then
  source "$SCRIPT_DIRECTORY/common.sh"
else
  printf "[ERROR]: The shared helper module is missing: %s\n" "$SCRIPT_DIRECTORY/common.sh" >&2
  exit 1
fi

# Displays the usage text.
function print_usage {
  printf "Usage: %s [OPTIONS]\n" "$0"
  printf "\n"
  printf "One-sentence description of what the script does.\n"
  printf "\n"
  printf "Options:\n"
  printf "  -h, --help    Show this help message and exit\n"
}

# Task-specific pure functions take arguments and return values.
# They do not reach for globals or print inside computation logic.

function main {
  while [[ $# -gt 0 ]]; do
    case "$1" in
    -h | --help)
      print_usage
      exit 0
      ;;
    *)
      print_error "Invalid option: $1"
      print_usage
      exit 1
      ;;
    esac
  done

  # Root guard: the entry point validates its operating directory first.
  if [ -z "$ROOT_DIRECTORY" ]; then
    print_error "ROOT_DIRECTORY is not set."
    exit 2
  fi

  # validation (dependency/file checks), then the work.
}

main "$@"
exit 0
```

## References

- `code-philosophy`: the general source-comment rule this skill specialises.
- `formatting-linting`: the shell format and lint steps.
- `managed-files`: `scripts/common.sh`, `format.sh`, `lint.sh` are
  policy-deployed.
- `fix-as-you-go`: warning-level lint findings are always fixed, never deferred.
