---
name: angular-modernize
description: Move an Angular codebase to current APIs one official migration per pull request, in a safe order, checked by build, lint and tests.
---

# Modernizing an Angular codebase

Start with `angular-context`.

## Find what can run

- `ng generate @angular/core: --help` lists the migrations this project's version really has. Trust this list over
  any memory, including `memory/angular-versions.md`.
- For each candidate, estimate how many files it would touch (search for the old pattern: `*ngIf`, `@Input(`,
  `constructor(private`, `ngClass`…). Skip a migration with nothing to do, and a migration the owner declined
  (`memory/project-notes.md`).
- If one of your modernization pull requests is still open, propose nothing new: say so in one line.

## Recommended order

`standalone` → `control-flow` → `inject` → `signal-inputs` → `outputs` → `signal-queries` → `self-closing-tag` →
`cleanup-unused-imports` → `route-lazy-loading` → (21+) `common-to-standalone`, `ngclass-to-class`,
`ngstyle-to-style` → (22.1+) `service`.

Propose **one** migration: the first in this order that has work to do. Say what it changes, how many files, and the
risk. Then wait for the owner's yes.

## Run it (only after the owner says yes)

A worker, in a new worktree, on a new branch:

1. Run the check command first: keep the result and the number of tests. If it already fails, stop and report.
   Then `ng generate @angular/core:<migration>`, committed alone. On a large project, one folder at a time with
   `--path <folder>`.
2. Read the migration's options with `--help` first. The signal migrations can leave TODO comments
   (`insertTodos`) or go further in a best-effort mode: say which option you used.
3. Run the project's check command. A migration can leave code that compiles but behaves differently (inputs that
   were written to, queries read too early): read the diff, not only the result. The diff must hold only what this
   migration does: no other refactor, no reformatting.
4. Search again for the old pattern. Report what is left, and why.
5. One pull request per migration: what it changed, how many files, what was fixed by hand (in separate commits),
   the number of tests before and after, what it left as TODO.

## Special cases

- **Zoneless and `OnPush`**: if the Angular CLI MCP server is there, use its `onpush_zoneless_migration` tool: it
  writes a plan, it does not change files. Present the plan; never switch a large app to zoneless in one pull
  request.
- **Tests**: `ng generate @schematics/angular:refactor-jasmine-vitest` is stable since 22.0. The Karma to Vitest
  migration is experimental: say so before proposing it.
- Third-party library migrations (Material, NgRx): only through their own `ng update` steps, never by hand.

## Never

- Never two migrations in one pull request.
- Never hand-write a change that an official migration does: run the migration.
- Never invent a migration name: it must appear in `--help`.
- Never edit, skip or delete a test by hand to make the check pass. Report the failing test and wait.
