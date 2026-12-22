# workflows — rules for agents

Reusable GitHub Actions workflows; what each one does and how callers use it is in
[README.md](README.md).

## Working rules

This file alone is enough to work in the repo; each person's own global agent rules may
add to it, never relax it.

- **Worktree per task**, under your own home, cut from a freshly fetched origin; never
  commit to `main`: `git fetch origin && git worktree add ~/worktrees/workflows/<task> -b <task> origin/main`.
  Never `git stash` (every worktree of a checkout shares the stash).
- **Pull requests** open ready, never draft, with a Conventional Commits title and
  auto-merge armed (`gh pr merge --auto --squash`). When a check fails, fix the code: never
  weaken a gate or a test, or edit a workflow, to make it pass.
- **Fix root causes.** No swallowed errors, fallbacks that mask a failure, suppressed lint
  or type errors, or stubs reported as done. If it cannot be fixed properly, stop and say so.
- **Ask an owner first** about choices that are costly to reverse (interfaces, data models,
  new dependencies, architecture), with the trade-offs. Decide reversible details yourself
  and say what you chose.
- **Shared hosts.** Kill only pids you started, never by name or pattern. Never touch another
  person's home, worktree or processes. Root and `sudo` are human-only.
- **Never read secret-bearing files** (`.env`, private keys, credential files); refer to a
  value by its variable name.
- **Durable knowledge** (decisions, traps) goes into this repo's docs by pull request, not
  into personal agent memory.

## This repository

- **It is public.** Write no secret, private host detail, private repository content or
  personal information in code, docs, commits or pull requests.
- **Callers depend on it.** Workflow inputs, secrets, job ids and job names are public
  interfaces: `evidence / check` is a required check elsewhere, so a rename blocks merges
  there. A breaking change is a major release and an "ask an owner first" change.
- Pin every `uses:` to a full commit SHA with a version comment (`check-pins` enforces it).
- Releases belong to release-please: never tag or bump a version by hand.

## Checks

```bash
actionlint                                  # needs shellcheck on PATH
python3 -m unittest discover -s tests -v    # needs jq
```
