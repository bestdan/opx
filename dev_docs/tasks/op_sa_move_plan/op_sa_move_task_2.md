---
title: "dotfiles: remove personal identifiers from op-sa's tests and generic docs"
priority: high
size: 3
status: new
created: 2026-12-14
source_branch: bestdan/op-sa-into-opx-plan
parent: op_sa_move
is_blocked_by: op_sa_move_task_1
related_files:
  - dotfiles:op/op_sa.test.sh
  - dotfiles:op/op_sa_owner.test.sh
  - dotfiles:dev_docs/1password-service-account.md
  - dotfiles:dev_docs/decisions/2026-12-13-op-sa-*.md
  - dotfiles:dev_docs/decisions/2026-12-14-op-sa-absolute-op.md
tags: [op-sa, dotfiles, publish]
---

Part of [[op_sa_move_plan]].

## Context

Task 4 copies op-sa's code, tests and generic decision records into opx, which is a public repo. On 2026-12-14 the
files that would be copied had these case-insensitive matches for real hostnames, the employer prefix, the account
address, the home directory or names of other private repos:

| File                                    | Matches |
| --------------------------------------- | ------- |
| `op/op_sa_owner.test.sh`                | 331     |
| `op/op_sa.test.sh`                      | 71      |
| `dev_docs/1password-service-account.md` | 42      |
| `op/lib/op-sa-owner.sh`                 | 10      |
| `2026-12-14-op-sa-absolute-op.md`       | 9       |
| `op/lib/op-real.sh`                     | 1       |
| each of three earlier decision records  | 1       |

`op/bin/op`, `op/bin/op-sa`, `op/lib/op-sa-profile.sh` and `op/op_test_tree.sh` had none. Most matches in the tests
are fixture hostnames. Task 1 removes most of those in the owner library.

The cleaning happens here, in the private repo, so the copy in task 4 is clean from its first commit, and opx's history
never holds a value that has to be scrubbed from it later.

## Task

- Rename fixture hosts to neutral ones, such as `host-a` and `host-b` with hostnames `host-a.example`. Replace the
  refused-host prefix in fixtures with `WORK-HOST`. Task 1 has made both configurable, so the tests set them through a
  fixture `owner.conf`.
- Split `dev_docs/1password-service-account.md` in two:
  - **A generic playbook**, which moves in task 4: how op-sa works, how to provision, push and rotate, and the error
    messages decoded.
  - **A personal note**, which stays in dotfiles: which hosts this owner runs, the work-machine rule as it applies
    here, and the keyring setup on headless Linux.
- In the decision records that will move:
  - replace host and account specifics with the role they play ("the Linux dev host", "the personal account");
  - add a dated callout saying the specifics were generalized for publication.

  The decision-record rules allow dated callouts, and the body is otherwise not rewritten. A record whose reasoning
  depends on a specific is left in dotfiles and listed in task 4 as not moving.
- Add a dotfiles test that greps the files listed in task 4 for a private denylist of identifiers and fails on any
  match. The test stays in dotfiles. Its list is what can't be published, so it must never be copied into opx.

## Acceptance Criteria

- **Code-enforced:**
  - The new publication check passes on the files task 4 will copy, and fails when a known hostname is put back into a
    fixture. That second case is a negative test inside the suite.
  - `just test op_sa` passes.
- **User-run:**
  - Read the generic playbook from start to end as someone who is not the owner. No step depends on knowing this
    owner's machines.
