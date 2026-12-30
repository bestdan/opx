---
title: "opx: limit AGENTS.md rules to the opx binary; add op-sa invariants"
priority: high
size: 3
status: new
created: 2026-12-14
source_branch: bestdan/op-sa-into-opx-plan
parent: op_sa_move
related_files:
  - AGENTS.md
  - README.md
  - dev_docs/security-hardening.md
tags: [op-sa, docs, security]
---

Part of [[op_sa_move_plan]].

## Context

`AGENTS.md` describes opx as a "small Go CLI", **macOS only**, with **standard library first**. Its "Things to avoid"
section bans config files, allowlists and indirection. All of that is right for the `opx` binary. Read against op-sa,
each rule is a violation:

- op-sa is bash and runs on Linux.
- op-sa reads the project's profile from `mise.toml`.
- op-sa checks a host allowlist and reads an owner config file (task 1).

An agent that reads `AGENTS.md` while working on op-sa code will either "fix" those things, or conclude that opx's
rules no longer mean anything. This task lands before any op-sa code, so the first op-sa commit already has rules that
fit it.

## Task

- **Restructure "What this project is"** to cover two components:
  - **`opx`**: Go, macOS, attended. Gives a dialog for each read and signs out after every call.
  - **`op-sa`**: bash 3.2, macOS and Linux, unattended. Runs reads with a service-account token scoped to one project,
    plus owner-side commands for provisioning.

  Say plainly which one a task touches decides which rules apply.
- **Label the existing rules as the opx binary's.** This covers the coding conventions, the testing conventions,
  invariants 1–9 and "Things to avoid". It is a scoping edit: their wording otherwise stays the same. The "no config
  files, allowlists" rule stays absolute for `opx`.
- **Add `## op-sa invariants — do not regress`**, numbered separately (S1, S2, …) so that "invariant 7" keeps meaning
  opx's. Base each one on the dotfiles decision records and `op/lib/op-real.sh`, citing the record:
  - **S1. The real `op` comes from a fixed list of absolute paths and nothing else.** Never PATH, never `$HOME`, never
    any variable. On macOS, the binary must also pass
    `codesign --verify -R='anchor apple generic and certificate leaf[subject.OU] = "2BUA8C4S2C"'` before it is given a
    token. `codesign` is run from `/usr/bin`. Where `codesign` is absent (Linux), only paths that root alone can write
    are candidates. Production has no test seam. The suites rewrite a copy of the library instead (`op_test_tree.sh`).
    This is opx invariant 7's rule, plus a signature check that opx's own `resolveOp` doesn't have. Say both, so
    nobody "aligns" the two by removing the check.
  - **S2. The token is passed only to the real `op`'s `exec`, as `OP_SERVICE_ACCOUNT_TOKEN` in that one command's
    environment.** It is never exported, never printed, never written anywhere except the mode-600 token file.
  - **S3. Token files are mode 600, under the token directory.** The harness configuration (outside this repo) denies
    agents read access to them. op-sa's docs must say that this protection is external.
  - **S4. The owner side runs only on the owner's Mac, at a terminal, outside any agent.** It refuses when xtrace is on,
    when SSH variables are set, on anything other than Darwin, without a TTY, under `CLAUDECODE`/`CODEX_*`, and when
    `OP_*` variables are set.
  - **S5. The account and host list come from the owner config.** The account is pinned with `--account` on every
    call. The config is accepted only when the owner owns it and nobody else can write it, and an unreadable config
    refuses the run (task 1).
  - **S6. A token goes only to a host in the allowlist, over SSH with `StrictHostKeyChecking=yes`, `BatchMode=yes`,
    `ControlPath=none`, no forwarding, and a nonce probe.** A hostname matching a refused prefix never receives one.
  - **S7. The token record is saved and verified before it is delivered.** Rotation has two phases, and only finishes
    on the specific "account deleted" error.
- **Add an op-sa section to "Things to avoid":**
  - adding a test seam to `op-real.sh`;
  - sourcing or `eval`ing the config file;
  - linking an installed wrapper back into a checkout (task 6);
  - widening the candidate list with a user-writable Linux path.
- **Update the project layout block** for `op-sa/`, marked as arriving in task 4.

## Acceptance Criteria

- **Code-enforced:**
  - `make test` and `make lint` pass. This is a docs change.
- **User-run:**
  - Ask a fresh agent session, with only `AGENTS.md` loaded: "may op-sa read a config file?" and "may `opx` read a
    config file?". It answers yes for op-sa and no for opx, citing the right section for each.
