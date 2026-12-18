---
name: angular-update
description: Check for a newer Angular version, explain what changes for this project, and after the owner's yes update one major version per pull request with ng update.
---

# Updating Angular

Start with `angular-context`.

## Check

1. Installed version (lockfile) against the latest stable release: `npm view @angular/core version` (or the
   project's package manager equivalent). Ignore `next` and `rc` versions unless the owner asks.
2. `ng update` with no arguments lists what can be updated. Read it; change nothing.
3. Nothing new: say so in one line and stop.

## Plan (report, then wait)

- One major version at a time: 19 → 20 → 21, never 19 → 21.
- Read the official guide for this step: <https://angular.dev/update-guide> (from, to, the project's options).
- List what the automatic migrations will do (`memory/angular-versions.md`). Warn about large diffs, for example
  `ChangeDetectionStrategy.Eager` added everywhere when going to v22.
- List third-party Angular libraries and whether they already support the target version (their
  `peerDependencies`). Material, NgRx and Nx have their own `ng update` steps: list them, in order.
- Node and TypeScript versions the target needs.
- End with: the plan in numbered steps, the expected effort, and the question "Shall I open the pull request?".

## Update (only after the owner says yes)

A worker, in a new worktree, on a new branch:

1. Start from a clean tree.
2. `ng update @angular/core@<N> @angular/cli@<N> --create-commits` (one commit per migration: the pull request
   stays readable). With Nx: `nx migrate` instead, following Nx's own steps.
3. Then the third-party libraries, one `ng update` each, same flag.
4. Run the project's check command. Fix what the update broke, in separate commits, or stop and report.
5. Open one pull request: versions from and to, the migrations that ran, what was fixed by hand, what is left
   (deprecations, `strictTemplates: false` written by the migration, `$safeNavigationMigration()` calls to clean up).

## Never

- Never `--force` without the owner's explicit yes, and never to hide a peer dependency conflict.
- Never skip a major version.
- Never mix a feature change into the update pull request.
- If the check fails and the fix is not small and obvious, stop and report instead of rewriting code.
