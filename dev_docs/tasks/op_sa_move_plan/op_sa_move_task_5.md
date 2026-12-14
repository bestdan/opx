---
title: "opx: CI for the op-sa bash suites on Linux and macOS"
priority: medium
size: 2
status: new
created: 2026-12-14
source_branch: bestdan/op-sa-into-opx-plan
parent: op_sa_move
is_blocked_by: op_sa_move_task_4
related_files:
  - .github/workflows/ci.yml
tags: [op-sa, ci]
---

Part of [[op_sa_move_plan]].

## Context

opx's CI runs only Go jobs on `macos-latest`: vet, test, build and cross-compile. The op-sa suites need bash, `jq` and
shellcheck. They also need a Linux runner, because the host side takes a different branch there: with no `codesign`,
the only candidate is `/usr/bin/op`. dotfiles' `tests.yml` has a single `ubuntu-latest` job, so the macOS branch
(the `codesign` check) has never run in CI. This job covers both platforms.

## Task

- Add an `op-sa` job to `.github/workflows/ci.yml`. Run it as a matrix over `ubuntu-latest` and `macos-latest`, with
  `make lint-op-sa` and `make test-op-sa`.
- Pin shellcheck to the version dotfiles pins. dotfiles' `tests.yml` explains why the runner image's own shellcheck is
  not used. Install it the same way.
- On macOS, run the suites with `/bin/bash`, which is 3.2, not Homebrew's bash. op-sa is written for 3.2, so a
  4.x-only construct then fails in CI.
- No job may reach a real `op` or a 1Password account. The suites run against the `op_test_tree` copy with stub
  candidates. A job that finds a real `/opt/homebrew/bin/op` on the runner must still use the stub, and the suites
  already refuse when the rewrite fails to take.

## Acceptance Criteria

- **Code-enforced:**
  - Both matrix legs pass on the PR.
  - A deliberate `declare -A` in a scratch commit fails the macOS leg. Check this once, then drop the commit.
- **User-run:**
  - Make the new job names required checks in the repo's branch ruleset, once they have passed on `main`. This needs
    admin, so it is the owner's step.
