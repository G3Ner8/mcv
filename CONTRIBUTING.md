# Contributing to mcv

How to work on mcv itself. For what mcv does and how to use it, read the [README](README.md); for
how it is built, [docs/architecture.md](docs/architecture.md).

## Setup

You need bash 3.2 or newer, git 2.28 or newer (the tests use `git init -b`), jq 1.5 or newer, perl
(one watcher test times when lines arrive), and [shellcheck](https://www.shellcheck.net/) for
linting. herdr is not needed for the tests; it is for trying a change for real. `make lint` is
clean with shellcheck 0.11.0; shellcheck 0.9.0, which Ubuntu 24.04 packages, reports three
SC2015 notes there and fails it.

To try a change in Claude Code without installing it, start a session with the plugin loaded from
your clone:

```
claude --plugin-dir /path/to/mcv
```

and pass the same flag to the workers you start by hand: `bin/mcv-herdr.sh spawn ... -- --plugin-dir
/path/to/mcv`. Without it, a worker has no mcv hooks, and `prompt` refuses it.

## Layout

```
.claude-plugin/   plugin.json (the plugin) and marketplace.json (this repo is its own marketplace)
skills/mcv/       SKILL.md, the coordinator's procedure
hooks/            hooks.json; every hook does nothing unless MCV_TASK names a task
bin/              mcv-herdr.sh (the only file that calls herdr), mcv-status, mcv-watch
tests/            test-*.sh, run.sh, fixtures/ (fake-herdr.sh, stub-herdr.sh)
docs/             commands.md (the scripts, for a person), architecture.md, adr/ (decision records)
```

## Checks

```
make check          lint, JSON and versions, the version check, then the whole test suite
                    (about seven minutes; do not switch or create branches meanwhile:
                    the suite fails when this checkout's refs change during a run)
make test           the test suite only
make test-hooks     the hook-guard test alone (what CI runs)
make lint           shellcheck: bin/ at style level, tests/ at warning level
make version-check  a change to bin/, skills/, hooks/ or .claude-plugin/ since origin/main
                    (or BASE=<ref>) needs a new version
```

Run `make check` before every commit. CI runs only lint, the JSON check, the version check (on
pull requests) and the hook-guard test: the
rest of the suite starts many processes at once or measures time, which a shared runner does
badly, and the runner is kept light on purpose.

## Writing code

- **bash 3.2 compatible.** macOS still ships it: no associative arrays, no `${var,,}`, no `mapfile`,
  and guard empty arrays under `set -u` (`${a[@]+"${a[@]}"}`). Each script starts with
  `set -euo pipefail`.
- **shellcheck clean.** A `# shellcheck disable=` line needs a comment saying why.
- **All herdr calls in `bin/mcv-herdr.sh`.** Every other file goes through it, so a change in herdr's
  CLI is fixed in one place.
- **Errors are one line** on stderr, `mcv-herdr: <command>: <reason>`, exit 1. No raw shell or jq
  error reaches the caller. Exit 2 means the caller asked for something the script does not have:
  an unknown command in `mcv-herdr.sh` (which then prints its usage text), and an unknown kind or
  a worker kind without `MCV_TASK` in `mcv-status`. Wrong arguments to a known `mcv-herdr.sh`
  command are an error like any other: one line, exit 1.
- **Hooks stay opt-in.** A plugin hook runs in every session where mcv is installed. It must exit 0
  with no output unless `MCV_TASK` names a task mcv started; `tests/test-hooks.sh` checks this.
- **Comments are plain prose** and say why, not what. No markers or emoji in code comments.

## Tests

- Write the failing test first, see it fail against the current code, then fix.
- Tests use `tests/fixtures/fake-herdr.sh`, which does the git work for real, so git behaves as it
  does under herdr. Never call the real herdr from a test, and never touch `~/.claude/mcv`: point
  `MCV_HOME` at a temporary folder.
- A test file changes into its temporary folder before anything else. A git command given an empty
  path (`git -C "$wt"` after a spawn that failed) runs in the current folder, and three empty
  commits reached this repository that way. `tests/test-isolation.sh` runs every test file from
  inside a scratch repository against a broken spawn, and `tests/run.sh` fails when the refs of
  this checkout change during a run.
- A behaviour that only real herdr or a real Claude worker can show (a dialog, a signal, what a
  worker sees) is checked by hand; say in the pull request what you ran and what it showed.

## Commits and pull requests

- Branch from `main`; never commit to it directly.
- [Conventional Commits](https://www.conventionalcommits.org/): `feat(scope):`, `fix(scope):`,
  `docs:`, `test:`, `ci:`, `refactor:`. The body says why, and what was checked.
- One change per pull request. Its description says what changed, why, and how it was tested,
  marking what was run against real herdr apart from what only the tests show.
- A decision that changes how mcv is built, or rules something out, gets an ADR in `docs/adr/`.

## Releases

mcv uses [SemVer](https://semver.org/). Claude Code keys its plugin cache on the version:
`/plugin marketplace update` fetches new commits, but an installed copy is replaced only when the
version changes (measured: a merge without one left the installed copy as it was). So every pull
request that changes what users install (`bin/`, `skills/`, `hooks/`, `.claude-plugin/`) is a
release, and CI refuses one that does not raise the version. To release:

1. Raise the version in `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` and the
   skill's `metadata.version` (`make json` checks the three match): the patch number for fixes,
   the minor number for new behaviour.
2. Add a section for it in `CHANGELOG.md`, with the date.
3. Merge, then tag the merge commit `vX.Y.Z` and push the tag.

Users then get it with `/plugin marketplace update mcv`, then by quitting Claude Code and starting
it again: a running session keeps the version it started with, through `/clear` too (see the
README).
