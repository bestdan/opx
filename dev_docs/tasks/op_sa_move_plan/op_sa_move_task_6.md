---
title: "opx: copying install for op-sa, plus the op-sa plugin skill"
priority: high
size: 5
status: new
created: 2026-12-14
source_branch: bestdan/op-sa-into-opx-plan
parent: op_sa_move
is_blocked_by: op_sa_move_task_4
related_files:
  - Makefile
  - scripts/
  - skills/op-sa/SKILL.md
  - .claude-plugin/plugin.json
  - .claude-plugin/marketplace.json
tags: [op-sa, install, security]
---

Part of [[op_sa_move_plan]].

## Context

**How op-sa is installed today, and the hole that leaves:** dotfiles' `setup.d/65-op.sh` symlinks `~/.local/bin/op`
and `~/.local/bin/op-sa` into the dotfiles checkout, "so edits in the repo propagate live". The agent sandbox allows
writes anywhere under `~/src`. So a sandboxed command can rewrite `op/bin/op` or `op/lib/op-real.sh` in that checkout.
The next approved unsandboxed `op` call then runs the rewritten script, with the token it reads from the file the
sandbox stopped that same command from reading. The symlink turns a sandboxed write into an unsandboxed token read.

**What a plugin can't do:** a Claude Code plugin can ship skills and hooks, but it can't put a binary ahead of the real
`op` on `PATH`. Codex has no plugin delivery at all. So installation stays a separate step that each host's setup runs.

## Task

- Add `make install-op-sa` (backed by `scripts/install-op-sa.sh`). It:
  - copies `op-sa/bin` and `op-sa/lib` into a versioned directory under `~/.local/share/op-sa/<version>/`;
  - points `~/.local/bin/op` and `~/.local/bin/op-sa` at that copy;
  - makes the copy read-only (`chmod -R a-w`).

  The version is the `git describe` of the source tree, and the install refuses a dirty tree. Reinstalling the same
  version is a no-op, and a new version replaces the links in one step: write a temporary symlink, then `mv -f`.
- Put `~/.local/share/op-sa/**` on the dotfiles sandbox `denyWrite` list, and add `Edit`/`Write` permission denies for
  it. Like `~/.config/op-sa` in task 1, this lives in the harness configuration in dotfiles. Make the change in task 7's
  PR, and name it in the install script's output.
- `op-sa check` reports where the running copy came from (`readlink -f` of itself) and warns when that path is inside a
  git checkout. That catches an install that still uses symlinks.
- Add `skills/op-sa/SKILL.md`, adapted from the generic playbook: when to use op-sa rather than opx; the error messages
  decoded (`promptError`, `authorization timeout`, no profile); and running `op-sa which` and `op-sa check` unsandboxed.
  Point to `dev_docs/op-sa-playbook.md` for the details. The skill must not suggest any owner subcommand to an agent:
  those are the owner's to run at a terminal, and the harness denies them.
- In the same change, fix `skills/1password-scaffold/SKILL.md` (Step 5, AI Agent). It currently tells users to
  launch an agent with `OP_SERVICE_ACCOUNT_TOKEN=<token> op run … -- claude`, which puts the token in the agent's own
  environment. That is what op-sa exists to prevent. Point it at op-sa instead, and bump that skill's version.
- Bump the plugin `version` in both `.claude-plugin/*.json` manifests.
- Document in the README:
  - the install;
  - that Codex users run the same `make install-op-sa`;
  - that the permission rules belong in each harness's own configuration.

## Acceptance Criteria

- **Code-enforced:**
  - A bash test runs the install script against a temporary `HOME` and checks:
    - the links resolve into `~/.local/share/op-sa/<version>/`, not into the checkout;
    - the copy has no write bits;
    - the install refuses a dirty tree;
    - a second install of the same version changes nothing.
  - `op-sa check` warns when the running copy is inside a git checkout, tested via the test tree.
- **User-run:**
  - On a Mac and a Linux host: run `make install-op-sa` from an opx checkout, then `op-sa check`. It reports the
    installed copy, and a read through the wrapper works over SSH.
  - From a sandboxed agent session: a write to the installed copy is denied.
