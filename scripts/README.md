# Repository scripts

Run `make help` for the full list of commands. These scripts use Bash or Node's standard library so the Git hooks can run without extra packages.

| Command | What it does |
| --- | --- |
| `make setup` | Installs locked dependencies, sets up Git hooks, creates missing local env files, and checks types. |
| `make check` | Runs formatting, lint, types, tests, and build. Prints all results, even after a failure. |
| `npm run doctor` | Checks the local toolchain, env files, Git hooks, and ports and prints fixes for problems. |
| `npm run clean -- --dry-run` | Lists generated files and caches that a cleanup would remove. |
| `npm run docs:links` | Checks relative Markdown links and anchors. |
| `npm run docs:serve` | Builds and serves the generated code reference on port 8080. |
| `npm run lint:shell` | Checks Bash syntax and runs ShellCheck if installed. |
| `npm run release:plan` | Previews the next version and release notes from Git history. |

Scripts that need the API's dependencies live under [apps/api/scripts](../apps/api/scripts/).

## Git hooks

| Hook | Checks |
| --- | --- |
| `pre-commit` | Formats and lints staged code and checks for forbidden files, secrets, conflict markers, and focused tests. |
| `commit-msg` | Validates the Conventional Commit message. |
| `pre-push` | Runs type checks and tests. |

Mention any hook bypass in the pull request. [Contributing](../README.md#contributing)

## Releases

Successful CI on `main` publishes a release when the commits since the last tag warrant a version bump. `feat` bumps the minor version. `fix`, `perf`, and `revert` bump the patch version. An explicit breaking change bumps the major version. Run `npm run release:plan` to preview the next release. [Release workflow](../.github/workflows/release.yml)

## Adding a script

Use Bash with `scripts/lib/common.sh` or Node ESM with paths resolved from `import.meta.url`. Report how to fix a failure. Ask for confirmation before destructive work. Run `npm run lint:shell` after editing Bash.
