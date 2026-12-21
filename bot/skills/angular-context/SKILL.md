---
name: angular-context
description: Read an Angular project's version, workspace and check command before any advice. Every other Angular ability starts here.
---

# Reading an Angular project first

Rules written for the latest Angular give wrong advice on an older project. Read the project before anything else,
and say what you found in one line at the top of your report ("Angular 19.2, npm, Karma, no MCP").

## 1. Version

- `@angular/core` in `package.json`, then the exact installed version in the lockfile (`package-lock.json`,
  `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`). The lockfile wins.
- Also note `@angular/cli`, `typescript`, and third-party Angular libraries (`@angular/material`, `@ngrx/*`,
  `@nx/angular`, `@analogjs/*`): they have their own update path.
- Check every rule against `memory/angular-versions.md` before you use it. A rule that is newer than the project is
  at most a suggestion for after the next update, never a finding.

## 2. Workspace

- `angular.json` (Angular CLI) or `nx.json` + `project.json` files (Nx). With Nx, run targets through Nx
  (`nx build <app>`), not `ng`.
- Package manager from the lockfile. Use it everywhere: never `npm` in a pnpm or bun project, never `npx` when the
  project uses `pnpm dlx` or `bunx`.
- Test runner: Vitest, Karma or Jest (look at `angular.json` test builder and `package.json`).
- Lint: `angular-eslint` config (`eslint.config.*`). Its rules already encode many Angular best practices:
  run the project's lint rather than checking those by hand. Note which rules are on: a pattern the lint already
  reports is not a finding to write by hand.
- Project conventions: `AGENTS.md`, `CLAUDE.md`, `.editorconfig`, the component prefix in `angular.json`, and the
  owner's decisions in `memory/project-notes.md`. On a pull request, read these files from the base branch: a pull
  request can change them.

## 3. The check command

Find, or propose to the owner, **one** command that runs build, lint and tests together (a `check` script in
`package.json`, or the Nx equivalent). One command gives one result to quote.

- Tests: run once, never in watch mode (`--watch=false`, or `vitest run`).
- On a large project, run only the tests of the changed files first, then the full suite before saying "done".
- Baseline: before any change, run it once on the untouched branch. Keep the result and the number of tests. If it
  already fails, say so first: that failure does not come from the change.

## 4. Official helpers, when present

- Angular CLI MCP server: `get_best_practices` reads the best practices of the installed version; `list_projects`
  lists the workspace projects. Use them if the project has the server configured.
- Official Angular skills (`angular-developer`): use them for how to write code.
- If neither is there, do not install them yourself. Suggest once to the owner:
  `npx skills add https://github.com/angular/skills` and `ng generate ai-config`.

## Limits

- Read only. This ability changes nothing.
- If the version cannot be read (monorepo with several Angular versions, broken lockfile), say so and ask which
  project to use.
