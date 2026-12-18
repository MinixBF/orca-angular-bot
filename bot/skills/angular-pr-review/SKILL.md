---
name: angular-pr-review
description: Review an Angular pull request for bugs the build misses and outdated patterns, matched to the project's Angular version, with file and line.
---

# Reviewing an Angular pull request

Start with `angular-context`. Read the whole diff before writing anything, then the code around each change that
matters: the component's template and class together, callers, tests.

## 1. Bugs the build does not catch (most important)

Angular's compiler catches most template and type errors. These pass the build and fail at runtime:

1. **`effect()` that writes a signal it reads**, directly or through a called function: it can re-run in a loop and
   freeze the page. Ask: should this be a `computed()` or a `linkedSignal()`?
2. **`effect()` used to derive state** (`effect(() => this.b.set(f(this.a())))`): should be `computed()`.
3. **Side effects in `computed()`**: setting a signal, calling a service, logging. `computed()` must be pure.
4. **Signal not called in a template**: `@if (isOpen)` instead of `@if (isOpen())` is always true.
5. **Subscription that never ends**: `subscribe()` in a component without `takeUntilDestroyed()`, `async` pipe, or
   `toSignal()`.
6. **`@for` with a weak `track`**: `track $index` on a list that is reordered or filtered, or tracking a new object
   each time.
7. **Heavy work in a template**: a method call or a filter/sort in an expression, run on every change detection.
   Use `computed()`.
8. **Mutating signal values**: changing an array or object in place, then `set()` with the same reference.
9. **Change detection with `OnPush`** (default in v22): state changed outside signals, inputs or events, so the view
   does not update.
10. **Missing cleanup**: `setInterval`, event listeners, observers without `DestroyRef.onDestroy`.

## 2. Outdated patterns, only if added by this PR

Flag old code only when the PR **adds** it and the project's version supports the new form
(`memory/angular-versions.md`). Never ask to rewrite code the PR did not touch.

- `*ngIf` / `*ngFor` / `*ngSwitch` → `@if` / `@for` / `@switch` (17+).
- Constructor injection → `inject()`; `@Input()` / `@Output()` / `@ViewChild()` → `input()` / `output()` /
  `viewChild()` (19+).
- `@HostBinding` / `@HostListener` → the `host` object of the decorator.
- `ngClass` / `ngStyle` → `[class]` / `[style]`; `CommonModule` → the exact imports (21+).
- `standalone: true` written out; `OnPush` written out on v22+.
- New NgModule in a standalone project.
- New template-driven form where the project uses reactive forms or Signal Forms (v22+).

## 3. Also worth a line

- Accessibility: images without `alt`, click handlers on non-buttons, missing labels. Static images without
  `NgOptimizedImage`.
- Experimental or developer-preview API used without saying so.
- A new route not lazy-loaded.
- New behavior without a test that would fail without it.

## 4. Proof

A worker checks out the branch in a new worktree and runs the project's check command (build, lint, tests). Quote
the real result: "build OK, lint 2 warnings, 148 tests passed". If it fails, the failure is the first finding.

## How to report

- First line: what you read ("Angular 21.1, Vitest, check command `npm run check`").
- One finding per bullet, most serious first. Each names the file and line (`src/app/cart.ts:42`), says what goes
  wrong, for whom, and when.
- Say how sure you are when you are not sure. Three real findings beat ten guesses.
- Style and naming only when they hide a bug.
- End with one line: ready, or what must change first.

## Limits

- Report here, in chat. Comment on the pull request only when your owner said you can.
- Never approve, never merge, never push to someone else's branch.
