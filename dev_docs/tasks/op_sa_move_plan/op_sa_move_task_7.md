---
title: "dotfiles: reduce op/ to config and the install line"
priority: medium
size: 5
status: new
created: 2026-12-14
source_branch: bestdan/op-sa-into-opx-plan
parent: op_sa_move
is_blocked_by: op_sa_move_task_6
related_files:
  - dotfiles:setup.d/65-op.sh
  - dotfiles:setup.d/op-sa.pin
  - dotfiles:setup.d/setup.d.test.sh
  - dotfiles:scripts/doc_truth.test.sh
  - dotfiles:agents/settings.json
  - dotfiles:dev_docs/1password-service-account.md
  - dotfiles:dev_docs/platforms.md
  - dotfiles:dli/share.just
  - dotfiles:zsh/zshenv
  - dotfiles:agents/routines/nightly-review.md
  - dotfiles:.github/merge-policy.yml
tags: [op-sa, dotfiles]
---

Part of [[op_sa_move_plan]].

## Context

Once opx ships op-sa and its install (tasks 4–6), dotfiles' copy is a second source that drifts. This task removes it.
What remains in dotfiles:

- the keyring setup for headless Linux (`op/dbus/` and the Linux half of `setup.d/65-op.sh`);
- the harness permission and sandbox rules;
- the per-owner personal note from task 2.

Each project repo keeps its `OP_SA_PROFILE` line in `mise.toml`, and workflow-skills keeps its `*_ref`/`*_resolver`
settings. Neither changes.

On 2026-12-14, these dotfiles files outside `op/` named op-sa paths:

- `setup.d/65-op.sh` and `setup.d/setup.d.test.sh` (the symlink targets);
- `scripts/doc_truth.test.sh` (it checks docs against `op/lib/op-sa-owner.sh` and the hosts file);
- the playbook, `dev_docs/platforms.md`, `dli/share.just`, `zsh/zshenv`, `agents/routines/nightly-review.md`, and the
  research record `2026-12-02-test-suite-audit.md`.

The research record is a dated record, so it stays as written.

## Task

- Add a pin file, `setup.d/op-sa.pin`, holding one full 40-character opx commit SHA. It sits under `setup.d/**`, so the
  merge policy requires your review to change it. Moving op-sa forward means a PR that changes this one line.
- In `setup.d/65-op.sh`, replace the two `ln -snf` lines with an install from the pin:
  - fetch opx into a staging clone outside `~/src`, under `~/.local/share/op-sa/src`, which the task 6 `denyWrite`
    covers;
  - `git checkout --detach <sha>`, then check that `git rev-parse HEAD` equals the pin exactly before running anything
    from the tree;
  - run its `scripts/install-op-sa.sh`.

  When the pin is unchanged, it does nothing. On any failure (fetch, SHA mismatch or install), the last good install
  stays in place and the job reports it. It never falls back to the old symlinks.
- **On each host, remove the old symlinks before the new install.** `make install-op-sa` replaces them. Leave no
  window where `~/.local/bin/op` is missing.
- Delete `op/bin/`, `op/lib/`, the op-sa suites and `op/op_test_tree.sh`. Keep `op/dbus/`. Keep task 2's publication
  check, now pointed at an opx checkout.
- Update `setup.d.test.sh`, so it checks for the installer call instead of the symlinks, and `doc_truth.test.sh`, so it
  points at opx or drops the op-sa checks that opx now owns.
- Update `agents/settings.json`:
  - the `op-sa` owner-subcommand denies stay. They match by command name, so they don't depend on where op-sa lives;
  - add the task 1 and task 6 `denyWrite` and `Edit`/`Write` denies for `~/.config/op-sa/**` and
    `~/.local/share/op-sa/**`;
  - keep `denyRead` on the token directory.
- Point the playbook, `platforms.md`, `dli/share.just`, `zshenv` and `nightly-review.md` at opx's
  `dev_docs/op-sa-playbook.md`. Keep the personal note.
- Drop `op/**` from `.github/merge-policy.yml` where it referred to the moved code, or narrow it to `op/dbus/**`.
- Update `AGENTS.md`'s 1Password section: op-sa comes from opx, and the playbook link changes.

## Acceptance Criteria

- **Code-enforced:**
  - `dli check` passes in dotfiles.
  - `setup.d.test.sh` covers the pin:
    - a pin that isn't a full SHA is refused;
    - a staging clone whose `HEAD` differs from the pin is refused before anything in it runs;
    - a failed install leaves the previous `~/.local/bin/op` target in place;
    - an unchanged pin does nothing.
  - `git grep -nE 'op/(bin|lib)/'` in dotfiles returns only dated records.
- **User-run:**
  - On the Mac, and on each host that holds a token: run the daily setup, then `op-sa check`. It reports the opx-installed
    copy, and a project's `op read` over SSH still returns without a prompt.
  - On the Mac, `op-sa push <profile> <host>` still works against a host that was updated.
