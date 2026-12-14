---
title: "opx: import op-sa from a named dotfiles commit"
priority: high
size: 5
status: new
created: 2026-12-14
source_branch: bestdan/op-sa-into-opx-plan
parent: op_sa_move
is_blocked_by: [op_sa_move_task_2, op_sa_move_task_3]
related_files:
  - op-sa/
  - Makefile
  - dev_docs/decisions/
  - dev_docs/README.md
tags: [op-sa, import]
---

Part of [[op_sa_move_plan]].

## Context

After tasks 1 and 2, the dotfiles `op/` tree holds no personal values, and its tests run against a fixture config.
This task copies it into opx as one commit.

History is not preserved, because the dotfiles history of these files contains the values tasks 1 and 2 removed, and
opx is public. The import commit names the dotfiles commit it came from, so a `git log` there stays one lookup away.

## Task

- Copy these from the named dotfiles commit:

  | dotfiles               | opx                                |
  | ---------------------- | ---------------------------------- |
  | `op/bin/op`            | `op-sa/bin/op`                     |
  | `op/bin/op-sa`         | `op-sa/bin/op-sa`                  |
  | `op/lib/*.sh`          | `op-sa/lib/`                       |
  | `op/op_sa.test.sh`     | `op-sa/test/op_sa.test.sh`         |
  | `op/op_sa_owner.test.sh` | `op-sa/test/op_sa_owner.test.sh` |
  | `op/op_test_tree.sh`   | `op-sa/test/op_test_tree.sh`       |

  Keep `bin/` and `lib/` side by side: the scripts find their libraries through `$(dirname self)/../lib`. Fix the
  relative path that `op_test_tree.sh` and the suites use to find the source tree.
- **Don't copy:** `op/dbus/`, which is dotfiles' keyring setup; the hosts file, which is now owner config; and any
  decision record task 2 listed as staying.
- Copy the generic decision records into `dev_docs/decisions/`, under their original filenames. Add
  `dev_docs/decisions/README.md` from the agent-guidance canonical copy. Add `dev_docs/README.md`, indexing
  `decisions/`, `designs/` and `tasks/`.
- Copy the generic playbook from task 2 to `dev_docs/op-sa-playbook.md`.
- Update the strings that tell the user where op-sa comes from. "Update its dotfiles checkout" becomes "reinstall op-sa
  from opx (`make install-op-sa`)". Leave `OP_SA_VERSION` at 2 unless open question Q4 decides otherwise.
- Add to the Makefile:
  - `test-op-sa`, which runs both suites with `bash`;
  - `lint-op-sa`, which runs shellcheck over `op-sa/`.

  Leave `make test` as Go only, so the Go CI job stays hermetic. Add `test-all-local` (or extend `test-all`) to run
  both.
- The import commit message names the dotfiles commit SHA and the PR that cleaned the files (task 2). It carries no
  other dotfiles history.

## Acceptance Criteria

- **Code-enforced:**
  - `make test-op-sa` passes on macOS and on Linux; on Linux, the owner suite's Darwin-only cases skip by design, as
    they do in dotfiles CI today.
  - `make lint-op-sa` is clean.
  - `make test` and `make lint` still pass and touch no bash.
- **User-run:**
  - Before pushing, run task 2's private publication check from dotfiles against this worktree's `op-sa/` and
    `dev_docs/`. It reports no match.
