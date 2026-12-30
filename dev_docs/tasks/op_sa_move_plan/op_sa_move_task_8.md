---
title: "opx: move the op-sa plan's lasting content into dev_docs/op-sa.md and delete the plan"
priority: low
size: 1
status: new
created: 2026-12-14
source_branch: bestdan/op-sa-into-opx-plan
parent: op_sa_move
is_blocked_by: op_sa_move_task_7
related_files:
  - dev_docs/tasks/op_sa_move_plan/
  - dev_docs/op-sa.md
tags: [op-sa, docs, cleanup]
---

Part of [[op_sa_move_plan]].

## Context

`dev_docs/tasks/op_sa_move_plan/` is scaffolding for this plan, not documentation. When the move is done, keep what
will stay true and delete the folder.

## Task

- Write `dev_docs/op-sa.md`, a live convention covering:
  - the two-component split (`opx` attended, `op-sa` unattended);
  - why op-sa's installs are copied rather than linked;
  - what stays in a dotfiles-style repo: the config, the harness rules, and the install line;
  - why the import kept no history.

  Link the decision records instead of repeating them.
- Make `AGENTS.md` link to `dev_docs/op-sa.md` from its op-sa section.
- Delete `dev_docs/tasks/op_sa_move_plan/`.

## Acceptance Criteria

- **Code-enforced:**
  - `make test` and `make test-op-sa` pass.
  - No file outside the deleted folder links into it (`git grep op_sa_move_` returns nothing).
- **User-run:**
  - Skim `dev_docs/op-sa.md` cold. It explains the setup without reference to this plan.
