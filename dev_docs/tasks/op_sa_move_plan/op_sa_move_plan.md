---
type: epic
title: Move op-sa into opx
status: active
owner: bestdan
created: 2026-12-14
---

# Move op-sa into opx

## Goal

Make opx the one place that handles 1Password access for agents. It would hold
two tools:

- **`opx`**: attended reads, with a dialog for each read and sign-out afterwards.
- **`op-sa`**: unattended reads with a service-account token scoped to one
  project.

`op-sa` covers the `op` wrapper, the host-side `op-sa` commands, and the
owner-side `provision`, `push`, `rotate` and `add-secret`. It lives today in
the private dotfiles repo, where it was built and reviewed. After the move,
dotfiles keeps only its own configuration and one install line, and
workflow-skills keeps only its `*_ref` and `*_resolver` settings.

Step 1 of the move is done: dotfiles now takes the real `op` from fixed
absolute paths and checks its code signature (`op/lib/op-real.sh`, decision
record `2026-12-14-op-sa-absolute-op`). This plan covers the rest.

## Scope and non-goals

In scope:

- moving the code, tests and generic decision records;
- making the personal values configuration;
- the agent rules in `AGENTS.md`;
- CI;
- installation.

Not in scope:

- **Any change to the `opx` binary or its nine invariants.** op-sa ships
  beside opx; it does not reach into it.
- **Rewriting op-sa in Go.** It is bash 3.2 and stays bash. A port would be a
  separate decision, made after it has run from opx for a while.
- **Renaming opx.** That is a separate decision, made after this plan lands.
- **The sandbox and permission rules that deny agents the token files and the
  owner subcommands.** They belong to each harness's configuration and stay in
  dotfiles. Task 6 checks that they still match the new paths.

## Approach

**opx is public and dotfiles is private, and that decides the order.** The
files that would move contain hostnames, the employer's hostname prefix, and
personal paths. The owner test suite alone has several hundred matches. So
the personal values become configuration and the fixtures are cleaned
**inside dotfiles first**. Only clean files are then copied across.

**This replaces two steps of the earlier outline:**

- **Moving with history is ruled out.** The dotfiles history of these files
  contains the same values, and `git filter-repo` would have to remove them
  from every commit. The import is one copy, and its commit names the dotfiles
  commit it came from. The history stays readable in dotfiles.
- **The step order is reversed.** The earlier outline moved the code (step 2)
  and then turned the values into configuration (step 3). This plan does the
  configuration first.

**op-sa gets its own rules in `AGENTS.md` before any op-sa code lands.** opx's
current "Things to avoid" bans exactly what op-sa needs, as written:
- config files and allowlists;
- platforms other than macOS;
- languages other than Go.

**Installation copies the files; it no longer creates symlinks into a
checkout.** Today `~/.local/bin/op` is a symlink into the dotfiles checkout.
The agent sandbox can write anywhere under `~/src`. So a sandboxed command can
rewrite the wrapper, or the `op-real.sh` it loads, and the next approved
unsandboxed `op` call runs that code with the token. Copying into a
directory outside the sandbox's write list closes that hole. The cost is that
an edit no longer takes effect until it is reinstalled.

## Tasks

1. [[op_sa_move_task_1]]: dotfiles: move the personal values out of the code
   and into an owner config file outside agent write reach.
2. [[op_sa_move_task_2]]: dotfiles: remove personal identifiers from the test
   fixtures and generic docs, so they can be published.
3. [[op_sa_move_task_3]]: opx: limit the `AGENTS.md` rules to the opx binary
   and add an op-sa section with its own invariants (C1).
4. [[op_sa_move_task_4]]: opx: import `op-sa/` (code, tests, generic decision
   records) from a named dotfiles commit, with Makefile targets.
5. [[op_sa_move_task_5]]: opx: CI jobs for the bash suites on Linux and macOS,
   plus shellcheck (C4).
6. [[op_sa_move_task_6]]: opx: `make install-op-sa`, a copying install into a
   location agents cannot write, plus the plugin skill (C3).
7. [[op_sa_move_task_7]]: dotfiles: cut `op/` down to the config file and the
   install line, then fix every reference.
8. [[op_sa_move_task_8]]: opx: move the plan's lasting content into
   `dev_docs/op-sa.md` and delete this folder.

Order: 1 → 2 → 4, and 3 → 4. Then 4 → 5 and 4 → 6. Finally 6 → 7 → 8. Tasks
1–2 (dotfiles) and task 3 (opx) can run in parallel.

## Decisions

Settled on 2026-12-14 after an independent consult (Codex, gpt-6.3-astra, read-only):

- **Owner config protection:** files you own, accepted only when no one else can write them, behind a sandbox
  `denyWrite` and `Edit`/`Write` denies. The home directory comes from the account database, never `HOME`. The hosts
  path is fixed. Root ownership would add little against an agent, because the executable it protects is
  user-owned too. Reopen this if the threat model grows to cover unsandboxed processes running as you.
- **Plugin skill:** ships in task 6. `skills/1password-scaffold` currently tells users to put a service-account token in
  the agent's environment, which contradicts op-sa, so the two are fixed together.
- **Host-version contract:** `OP_SA_VERSION` stays 2. Version 2 means "supports `install --vaults`", and a version
  number can't prove where a copy is installed. `op-sa check` (task 6) reports that instead.
- **Install source:** hosts install from a full commit SHA, pinned in dotfiles and bumped only by a reviewed PR. Chosen
  by the owner; the consult also favoured it, at 95%. The dotfiles merge policy already requires human review for
  `setup.d/**` and `op/**`, so every change to code that receives a token is deployed only after an explicit,
  reviewed decision, and rolling back means reverting one line. This holds only once the daily job stops running
  checkout files that agents can write. That fix is tracked separately, in dotfiles.

The size check found no contradictions: every task is size 5 or under, and no
task states a time budget, quota or limit that conflicts with another.
