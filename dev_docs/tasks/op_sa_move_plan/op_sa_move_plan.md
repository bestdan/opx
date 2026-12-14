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

## Open questions

- **Q1. Where does the owner config live, and what protects it?** The
  proposal is `~/.config/op-sa/owner.conf`, behind an agent sandbox `denyWrite`
  and a permission deny on `Edit`/`Write`. The owner side refuses the file when
  you don't own it or when anyone else can write to it. The weak point is that
  today's account pin is a compiled-in constant *precisely so* the environment
  cannot redirect it. A file is weaker than a constant unless agents cannot
  write it. Is a sandbox `denyWrite` enough, or should the file be root-owned?
- **Q2. Should hosts track opx `main` or a release tag?** Copying installs
  (task 6) need a source. A tag gives every host the same reviewed version,
  but needs a release step. `main` is simpler, and a bad merge reaches every
  host on the next daily run.
- **Q3. Does `op-sa` get its own plugin skill now?** The dotfiles playbook
  would become `skills/op-sa/SKILL.md`. Task 6 includes it. It could slip to a
  follow-up if the first five tasks are already big enough.
- **Q4. Does the host-version contract need a bump?** The owner side probes
  `op-sa --version` and refuses hosts older than `OWNER_MIN_HOST_VERSION`.
  Only the paths move, so the plan assumes `OP_SA_VERSION=2` stays. Only the
  error text changes, from "update its dotfiles checkout" to "reinstall op-sa
  from opx".

The size check found no contradictions: every task is size 5 or under, and no
task states a time budget, quota or limit that conflicts with another.
