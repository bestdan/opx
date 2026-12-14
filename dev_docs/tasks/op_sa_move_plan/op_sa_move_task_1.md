---
title: "dotfiles: move op-sa's personal values into an owner config file"
priority: high
size: 5
status: new
created: 2026-12-14
source_branch: bestdan/op-sa-into-opx-plan
parent: op_sa_move
related_files:
  - dotfiles:op/lib/op-sa-owner.sh
  - dotfiles:op/lib/op-sa-profile.sh
  - dotfiles:op/sa-hosts
  - dotfiles:op/op_sa_owner.test.sh
  - dotfiles:agents/settings.json
tags: [op-sa, security, dotfiles]
---

Part of [[op_sa_move_plan]].

## Context

The owner side, `op/lib/op-sa-owner.sh` (about 1,700 lines of bash 3.2), hard-codes four values that are specific to the
owner. A fifth, the host list, sits in a file inside the repo:

| Value                    | Where it is today                                                       | Why it is fixed                                                                                                 |
| ------------------------ | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Account sign-in address  | `OWNER_OP_ACCOUNT=my.1password.com`, line 44                            | Passed as `--account` on every call, so a second signed-in account (the work one) never receives a token. Fixed so the environment can't redirect it; guard 5 refuses `OP_ACCOUNT`. |
| Refused-host prefix      | `owner__is_work_host`, about line 596                                   | A personal token never goes to the work machine, whatever the host list says.                                   |
| Record vault             | the literal `Private`, about 20 places                                  | Where `op-sa-<profile>` items are kept.                                                                         |
| Token directory          | `OP_SA_DIR` defaults to `~/.config/op-service-account` (`op-sa-profile.sh:26`) | The host side reads tokens from here. Already overridable.                                               |
| Host allowlist           | `OWNER_SA_HOSTS` → `op/sa-hosts`, next to the library                  | Guard 8: the only hosts `push`, `provision` and `rotate` may send a token to.                                   |

opx is a public repo, so none of these values can be copied into it. They have to become configuration read from outside
the code. Everything that keeps them hard to tamper with today has to keep working.

The hole this task must not open is redirection. Today, to send a token to a different account or host, someone has to
edit a tracked file. With a config file, they only have to edit that file. The agent sandbox can write anywhere under
`~/src` and much of `~/.config`. So the file has to be one that agents cannot write.

## Task

- Add `op/lib/op-sa-config.sh`. It gives the owner side one place to load config from: `~/.config/op-sa/owner.conf`,
  a file of `key=value` lines. It is never sourced and never `eval`ed; it is parsed line by line with a fixed set of
  keys:
  - `account`
  - `record_vault`
  - `refuse_host_prefix`, which may appear more than once

  The hosts file is always `~/.config/op-sa/hosts`; no key can move it.

  An unknown key, a duplicate single-valued key or a malformed line refuses the run.
- The owner side refuses to start unless the config file and the hosts file are:
  - regular files, not symlinks;
  - owned by the current user;
  - writable by no one but the owner (mode `0600` or `0644`);
  - inside a directory that nobody but the owner can write.

  It prints the account and the hosts file path in its plan output before minting anything, so a redirection is visible
  before a token moves.
- **Find the owner's home directory from the account database (`id -un`, then
  `dscl . -read /Users/<user> NFSHomeDirectory`), never from `HOME`.** The caller sets `HOME`, so a config path built
  from it would be a path the caller chooses. That's the same argument as opx invariant 7.
- **Every directory on the path to the config must also be a real directory, not a symlink.**
- **There are no defaults for `account` or `record_vault`.** A missing key refuses the run, rather than falling back to
  the current values: if the file can't be read, nothing should run.
- `refuse_host_prefix` keeps the case-insensitive prefix match from `owner__is_work_host`. Keep the check in both places
  where it runs today: when the hosts file is parsed, and on the hostname the host reports during the probe.
- Move `op/sa-hosts` to `~/.config/op-sa/hosts`, keeping its format. Write `~/.config/op-sa/owner.conf` with today's
  values, using a one-time `op-sa config init` that prints the file it wrote. Running `init` again refuses rather than
  overwriting.
- Leave the host side alone: `OP_SA_DIR` still controls the token directory, and the host side doesn't read the owner
  config.
- In the dotfiles agent settings:
  - deny writes to `~/.config/op-sa/**` in the sandbox (`sandbox.filesystem.denyWrite`);
  - add permission denies for `Edit`/`Write` on that path.

  Reads stay allowed: the file holds no secret.
- Write a decision record, `dev_docs/decisions/<date>-op-sa-owner-config.md`. It covers:
  - why the account pin went from a constant to a file;
  - what protects the file;
  - why a missing value refuses the run.

## Acceptance Criteria

- **Code-enforced:**
  - `op/op_sa_owner.test.sh` gains cases that refuse each of these: a missing config file; a missing `account`; an
    unknown key; a duplicate `account`; a config file writable by group or world; a symlinked config file; a hosts
    file in a directory others can write; a symlinked directory on the config path; a forged `HOME`, which must not
    move the config path; a hostname matching `refuse_host_prefix`, in the hosts file and in the probe
    reply.
  - A test checks that no `my.1password.com`, no `Private` vault literal and no prefix literal remains in
    `op/lib/op-sa-owner.sh`, by grepping the file. Reserved profile names (`OWNER_RESERVED_PROFILES`) are 1Password's
    own vault names, not personal values, and stay.
  - The existing suites pass unchanged apart from fixture setup: `just test op_sa`.
- **User-run:**
  - On the Mac, `op-sa config init`, then `op-sa push <profile> <host>` to a host already provisioned: the plan output
    names the account and hosts file, and the push completes.
  - With a sandboxed agent session, confirm that agents cannot change the config: a write to
    `~/.config/op-sa/owner.conf`, an `mv` over it, and replacing the `~/.config/op-sa` directory are all denied.
  - `push` has no confirmation pause (`op-sa-owner.sh:989-1004`), so the printed plan is a disclosure, not a gate.
    Decide whether `push` should pause after it, as `provision` does.
