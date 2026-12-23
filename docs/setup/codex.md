# Codex Setup

DomainForge supports Codex through the global skill entry point at
`skills/SKILL.md`. This is the canonical path in the
[support scope](../reference/support-scope.md).

Codex installs **skills only** — not Claude Code `commands/`. Codex
reserves `/` for built-ins, so a `/domainforge:…` string fails there. Use `/skills`
and natural language instead.

## Install

Run the one-line bootstrap in [install.md](install.md#latest-main); updating and
removing are there too.

Restart Codex. Check the pack and installed links:

```bash
~/.domainforge/scripts/setup/doctor.sh
```

`doctor.sh` does not execute Craft. In Codex, run `/skills` and confirm that
**domainforge** appears before using the natural-language entry point below.

Installed path:

- `~/.codex/skills/domainforge`

Because this path is a symlink to `~/.domainforge/skills`, Codex sees:

- `~/.codex/skills/domainforge/SKILL.md`
- `~/.codex/skills/domainforge/workflow/*.md`
- `~/.codex/skills/domainforge/oop/*.md`
- `~/.codex/skills/domainforge/lang/*.md`

Works in **any project directory** — skills are global under `~/.codex/skills/`.

**Important:** start Codex **from your target project**, not from `~/.domainforge`:

```bash
cd /path/to/your-backend-project
codex
```

If `pwd` is `~/.domainforge`, relative paths like `docs/integration/foo.md` will be resolved in the **pack**, not your app repo. Use an absolute path or restart Codex after `cd` to your project.

Exception: when you are maintaining DomainForge itself, start Codex from the
DomainForge repository and treat that repository as the work target.

## Run DomainForge commands on Codex

1. Start Codex in your backend project: `cd /path/to/your-project && codex`
2. Type `/skills` and select **domainforge**
3. Prompt **without** a leading `/`:

```text
Use DomainForge craft: Start Discovery for the library loan domain. No code yet.
Use DomainForge craft: Implement borrow-book in python-fastapi
Use DomainForge refactor: Improve imported billing structure without changing behavior
Use DomainForge consult: Review billing boundaries without changing files
Use DomainForge test: Run the smallest useful tests for the borrow-book rule
Use DomainForge review: Review the current branch
Use DomainForge jira: Write one work card for borrow-book. Do not edit files.
```

One-shot (non-interactive):

```bash
codex exec "Use DomainForge craft: Add a single Email value object"
```

The `domainforge` skill routes Craft to the smallest OOP path, Refactor to
behavior-preserving work, Consult to advisory work, and Test to test-only work
without production changes.

Maintainers can run the authenticated positive/negative check with:

```bash
./scripts/ci/harness-smoke.sh live codex
```

This optional local check uses the maintainer's existing Codex authentication;
the repository does not require provider secrets.

## Related

- [Claude Code setup](./claude-code.md) — slash commands for Craft, Refactor, Consult, and Test
- [Antigravity setup](./antigravity.md) (global skill link)
