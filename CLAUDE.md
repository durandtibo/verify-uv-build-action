# CLAUDE.md

Guidance for coding agents working in this repository.

## Repository purpose

A GitHub composite action (`action.yaml`) that builds a Python package with `uv build` and verifies
the resulting wheel and sdist: name, version, `py.typed` marker and extras in the core metadata,
`twine check`, a clean install with its direct dependencies, the import, and type completeness
(pyright). All the logic lives in `scripts/*.sh` (bash, must work on GNU/Linux and BSD/macOS;
Windows is not supported and not tested) and is tested with
[bats](https://github.com/bats-core/bats-core) in `tests/bats/`: `verify.sh` (the entry point of
the action, also run locally with `PACKAGE_NAME=<pkg> bash scripts/verify.sh`), `lib.sh`
(shared helpers), `check_dist.sh`, `check_install.sh` and `check_types.sh`. Only `verify.sh` is
executable: the others are libraries sourced by it and called as functions with explicit
arguments. `scripts/requirements.txt` pins the default `twine` and `pyright` versions that
`verify.sh` runs through `uvx` (read by `lib.sh`; Dependabot bumps it). `action.yaml` only wires
the inputs to `verify.sh`.

`src/myproject/` and `pyproject.toml` are a small dummy Python package
used as the fixture that the action builds and verifies in CI. They are not part of the action. The
`dist/` directory holds local build output and is git-ignored. `review/target_state.md` is a
maintainer review of the design (the properties P1 to P14 and the problems found) and
`review/testing.md` is the testing strategy shared by the action repositories of `durandtibo` (the
properties T1 to T16); neither is part of the action.

`tests/` also holds the maintainer helpers of the CI, not part of the action: `cases.json` (the
action cases), `check_action_case.sh` (the assertions of `ci-action.yaml`), `check_export.sh` (the
exported archive, see `.gitattributes`), `check_bats_assertions.sh` (the bats assertions that pass
vacuously on bash 3.2) and `mutation_check.sh` with its list `mutants.txt` (breaks the scripts on
purpose and checks that the bats tests notice).

## Environment

- Use the `Makefile`; run `make help` to list targets. It includes `.make/all.mk`, which defines
  `format`, `lint` and `install-tools`; the root `Makefile` only adds the targets of this repo
  (`lint-bats`, `mutation-check`, `check-export`, `test-shell`, `test`, `all`, `clean`).
  `make install-tools` installs the lint and format tools.
- Do not edit `.make/`: it is a shared directory of makefiles synced by
  `bot-sync-shared-makefile.yaml`. Change the root `Makefile` instead.
- Run `make format`, `make lint` and `make lint-bats` before committing. Fix what they report
  instead of disabling rules.
- Run the shell tests with `make test-shell` or `bats tests/bats/` (install `bats-core` with
  `make install-bats` if missing). Some workflows and the action itself cannot be run locally; say
  so in the PR instead of claiming they pass.

## Git workflow

- One branch and one PR per logical change, branched from an up-to-date `main`. Never commit or
  push to `main`.
- Name branches `<type>/<short-description>` in kebab-case, with type one of: `feat`, `bugfix`,
  `hotfix`, `docs`, `refactor`, `perf`, `test`, `chore`, `ci`.
- Write commit messages and PR titles as a short imperative sentence starting with a verb such as
  `Add`, `Fix`, `Update`, `Remove` or `Improve`. Do not use conventional-commit prefixes like
  `docs:` or `feat:` (the type prefix is only for branch names). The squash-merge appends the PR
  number, so do not add one.
- PR descriptions cover what changed, what was deliberately left alone, and any behaviour change.
  Follow `.github/PULL_REQUEST_TEMPLATE.md`: remove its instruction line, fill in the summary and
  tick the checklist only for what was done.
- Do not escape special characters such as the backtick (`` ` ``) in PR titles and descriptions
  (no `\``): the escape characters are not rendered well. Write them as plain Markdown.
- On conflicts with `main`, merge `origin/main` into the branch; do not rebase and force-push.
- Update `README.md` when inputs, behaviour, or workflows change.
- Releases are immutable exact version tags (`v1.9`, ...). Do not create or move floating tags
  (`v1`, `latest`) and do not document them as an option.

## Action rules (`action.yaml`)

- Keep input names, defaults, and descriptions consistent with `README.md`. Renaming or removing
  an input is a breaking change and must be flagged.
- Pass inputs to scripts through `env:`, never by interpolating them in `run:`.
- Every `run:` step sets `shell: bash`, starts with `set -euo pipefail`, and fails with a clear
  `❌` message.
- Call helper scripts through `"$GITHUB_ACTION_PATH/scripts/<name>.sh"`, never a relative path, so
  they resolve when the action is used from another repository.
- Pin third-party actions in workflows and in `action.yaml` to commit SHAs with a
  `# ratchet:<owner>/<repo>@<tag>` comment, never to tags or branches.
- Workflows use least-privilege `permissions` and set `timeout-minutes` on jobs. Do not use
  `concurrency`.
- Ship everything by default and ignore only the big directories that the action does not use at
  runtime (`.gitattributes`: `.idea/`, `.make/`, `review/` and `tests/`). The archive is also what
  tools such as OpenSSF Scorecard read (the GitHub tarball applies `export-ignore`), so `README.md`,
  `SECURITY.md`, `CODEOWNERS` and `.github/` must stay in it. Do not ignore a small file to save
  space. When the action starts using a file of an ignored directory, move it or stop ignoring the
  directory, add it to `REQUIRED` in `tests/check_export.sh` and say so in the PR. Never make the
  action read the ignored directories. Check the archive with `make check-export` (it runs on the
  committed `HEAD`) or `git archive --worktree-attributes HEAD | tar t`.

## Shell script rules (`scripts/*.sh`)

- Must stay portable between GNU and BSD tools (`sed`, `tar`, `grep`, etc.).
- Keep logic in small functions so each can be unit tested; the main flow must be skippable when
  the script is sourced by tests.
- Quote all variables; validate inputs early with clear error messages and a non-zero exit code.
- Keep the header comment (description, usage, arguments, exit codes) in sync with the script.
- Code must pass `shellcheck` and `shfmt` via `make lint` / `make format`.
- A function that can fail is followed by an explicit `return 1` on failure
  (`cmd || { echo "❌ ..."; return 1; }`). Never rely on `set -e`: a caller in an `||` list turns it
  off.

## Workflow structure (`.github/workflows/`)

Files are prefixed by role:

- `ci.yaml`: entry point for pull requests, pushes to `main`, a nightly schedule and manual runs. It
  holds no steps, only jobs that call the reusable `ci-*.yaml` workflows below.
  - `ci-format.yaml`: two jobs, `make format` followed by `git diff --exit-code` (the files are
    formatted) and `make lint` (shell, Markdown, YAML, Makefile, TOML and workflow linters) plus
    `make lint-bats` (the bats assertions).
  - `ci-shell.yaml`: bats tests on the OS matrix.
  - `ci-shell-bash32.yaml`: bats tests on macOS with the system bash 3.2.
  - `ci-mutation-check.yaml`: breaks the scripts of `scripts/` on purpose (`tests/mutants.txt`) and
    fails if the bats tests do not notice (`make mutation-check`, `tests/mutation_check.sh`).
  - `ci-export.yaml`: checks the archive (`make check-export`, `tests/check_export.sh`).
  - `ci-action.yaml`: one file that tests both versions of the action, selected by the boolean
    input `use-released` (default `false`). `ci.yaml` calls it with `false`: the action from this
    checkout (`uses: ./`), i.e. the version not released yet. General behaviour runs on the OS
    matrix: `test` (the default usage) crosses the Python versions too, `test-main-usage` (the
    README matrix example) does not. The edge cases run on one runner: every package extra, and the
    failure and edge cases of `tests/cases.json` (one row per case: inputs, optional `setup`
    snippet, expected outcome). Add a case as a new row. `test-tool-versions` (the `twine-version`
    and `pyright-version` inputs) and `test-two-invocations` (a second call in the same job must
    not delete the files of the first) are edge cases that need their own job. The
    `test-latest-tools` job (latest twine and pyright) only runs on the schedule of `ci.yaml`.
- `nightly.yaml`: nightly entry point (schedule and manual runs) that calls `ci-action.yaml` with
  `use-released: true`, which runs the latest released action (pinned SHA) with the rows flagged
  `"released": true` in `tests/cases.json`. On a release, bump the pinned SHA (every
  `durandtibo/verify-uv-build-action@` line of `ci-action.yaml`), flip the `released` flags, give
  the released steps the new inputs and remove the `if: ${{ !inputs.use-released }}` of the jobs
  that only ran on the local action. `tests/check_action_case.sh` holds the assertions shared by
  the local and released runs.
- `ci-verify-workflows.yaml`: lints the workflow files themselves. It has its own triggers and is not
  called from `ci.yaml`, so it can be a required check.
- `lib-get-test-matrix.yaml`, `lib-get-package-extras.yaml`: reusable workflows that load the shared
  Python/OS matrix and the package extras once; callers pass them down through inputs.
- `bot-*.yaml`: scheduled automation that opens PRs or acts on runs (format files, pin actions,
  sync the shared `.make` subtree, cancel stale queued runs).
- `release-sign-assets.yaml`: on a published release (or manually for a tag), attaches a signed
  source archive (Sigstore bundle) to the release so the Scorecard Signed-Releases check has assets.
- `security-*.yaml`: dependency review and OSSF Scorecard.

`.github/dependabot.yml` bumps the pinned actions and `scripts/requirements.txt`.

Conventions:

- Set `permissions` on every job (including jobs that call a reusable workflow). Every workflow
  has `permissions: {}` at the workflow level (it grants nothing), never a grant.
- Each `ci-*` check is a `workflow_call` workflow that also has `workflow_dispatch`, so it can be
  run alone.
  Add a new check as a new `ci-<name>.yaml` plus a job in `ci.yaml`.
- Put `make` targets in the steps rather than duplicating commands, so local runs and CI match.
- Start each file with a comment saying what it does, and update it when the behaviour changes.

## Tests

- Each script in `scripts/` has its own `tests/bats/test_<script_name>.bats` file.
- The maintainer helpers of `tests/` are tested too (`test_check_action_case.bats`,
  `test_check_export.bats`), and `test_readme.bats` checks the README against `action.yaml`.
- End an assertion that is not the last command of a test (`[[ ... ]]` or `! cmd`) with
  `|| false`: on bash 3.2 (macOS) a failing one does not fail the test otherwise. `make lint-bats`
  checks it.
- One behaviour per test; build small throwaway wheels/sdists or mock external commands rather than
  calling the network.
- Cover success, failure, and edge cases (missing extras, empty lists, missing or invalid files).
- Every bug fix needs a regression test that fails without the fix.
- If a check fails for a real reason, report it rather than weakening the test.
- When a decision of a script changes (a comparison, an error path, a default), update its line in
  `tests/mutants.txt` (`name@@script@@test file(s)@@sed -E expression`, portable `sed` only). Run
  `make mutation-check`: a surviving mutation is a test that does not check what its name says, so
  fix the test, not the list.
- Changes to `verify.sh` are tested with `uv`/`uvx` mocked on `PATH` (`tests/bats/test_verify.bats`).
- Changes to `action.yaml` behaviour are covered by the `ci-action.yaml` matrix; extend it when
  adding an input or a check.

## Testing strategy

The strategy is the same for all the action repositories of `durandtibo`. The full reasoning and
the properties (T1 to T16) are in `review/testing.md`; the properties of this action (P1 to P14)
are in `review/target_state.md`. This repository follows it: the action cases are the rows of
`tests/cases.json`, read by `ci-action.yaml`, and checked by `tests/check_action_case.sh`.

Supported platforms (T4): Linux and macOS, and every Python version of `python_versions` (the
action runs in the Python of the caller). Windows is not supported and not tested. The README
claims the same.

Three levels:

1. **Code**: each script or function, tested alone with mocks (bats). It covers the logic and every
   edge case. No network, no GitHub.
2. **Local action**: the action from this checkout (`uses: ./`) in a real workflow
   (`ci-action.yaml`).
3. **Released action**: the latest stable release (`uses: durandtibo/verify-uv-build-action@<sha>`),
   run nightly with the cases flagged `"released": true` (`nightly.yaml` calls `ci-action.yaml` with
   `use-released: true`). Never run it on pull requests.

Rules:

- The action tests use the real `uv` and the real PyPI, never a fake, on a throwaway copy of the
  fixture. The effect of an input on a check (every edge case of the metadata, the install or the
  types) is a level 1 test with `uv`/`uvx` mocked.
- Test a behaviour at the cheapest level that can show it. The action tests (levels 2 and 3) check
  the contract and the wiring: inputs reach the script, outputs are set, the action fails on an
  invalid input. Do not re-test a script's logic there; add it to level 1.
- Split the action tests in two. **General behaviour** (the default usage, job `test`) runs on the
  full matrix: the OS and Python versions. **Edge cases** (one input, one invalid value, an unusual
  file, every package extra) run on one runner (`ubuntu-latest`) and do not cross the Python
  matrix. There is no reduced matrix on pull requests: the same matrix runs on pull requests,
  pushes and the schedule.
- Never write an OS or a Python version in a workflow: read the lists from
  `durandtibo/workflow-config-action` through `lib-get-test-matrix.yaml`, which is the same file in
  every repository. `ubuntu-latest` is the one runner of the edge cases. A case row without
  `python-version` gets the latest standard version of the matrix (`get-cases` in `ci-action.yaml`).
- The cases are a JSON table (a new case is a row, not a job). A row has no `"released": true` until
  the last release has the feature; the released run skips those rows.
- Every input has a case with an invalid value that asserts the action failed in the validation: it
  can only fail if the input reached the script, so it proves the wiring. Assert the value or the
  format of outputs, never just print them.
- One file, two versions: each job has a step `uses: ./` with `if: ${{ !inputs.use-released }}` and
  a step with the pinned release with `if: ${{ inputs.use-released }}`, and one verify step that
  reads `steps.local.outputs.x || steps.released.outputs.x`. A job that tests a feature the last
  release does not have runs on the local action only.
- Failure paths use `continue-on-error: true`, an `id`, and a step that asserts `steps.<id>.outcome`.
  Assert an id or an exact output, not a message. A negative test needs a positive run on the same
  runner before it, so it cannot pass for the wrong reason.
- Tests have no side effects outside the runner: throwaway files and copies of the fixture. If
  something cannot be tested in CI, write down which check covers it.
- Check what is shipped: the archive (`make check-export`) must contain every file the action needs
  and stay small, because `uses: ./` runs the whole checkout and hides a missing or misplaced file.
  The released run (level 3) is the second check that the shipped files are enough.
- Set `timeout-minutes`, `fail-fast: false` and `max-parallel` on matrix jobs. Put assertions
  shared by the local and released runs in one script, not in two workflows.
- Keep the README inputs and outputs in step with `action.yaml` (`tests/bats/test_readme.bats`).

## Reporting

- State which checks ran (`make lint`, `make format`, `make lint-bats`, `make check-export`,
  `make mutation-check`, `bats tests/bats/`) and which did not.
- Note that CI was not awaited.
- Report failures that already exist on `main` rather than hiding them.
