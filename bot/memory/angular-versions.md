# Angular versions: which rule applies from when

Reference notes, checked against the Angular source in December 2026 (Angular 22.3). Before trusting a line for an
older or newer project, check the project itself (`ng generate @angular/core: --help`, the update guide).

## Rules that depend on the version

"Migration since" is the first Angular version that ships the official migration. Before it, do not push the rule.

| Rule | Applies from | Official migration |
|---|---|---|
| Built-in control flow `@if`, `@for`, `@switch` instead of `*ngIf`, `*ngFor` | 17 | `control-flow` (17.0) |
| `inject()` instead of constructor injection | 18.2 | `inject` (18.2) |
| Lazy-loaded routes | 18.2 | `route-lazy-loading` (18.2) |
| `input()`, `output()`, `viewChild()` instead of decorators | 19 | `signal-inputs`, `outputs`, `signal-queries` (19.0) |
| Self-closing tags `<app-x />` | 19.2 | `self-closing-tag` (19.2) |
| Do not write `standalone: true` (it is the default) | 19 (best practices say v20+) | `explicit-standalone-flag`, run by `ng update` (19.0) |
| No `CommonModule`; import only the directives and pipes used | 21 | `common-to-standalone` (21.0) |
| `[class]` and `[style]` bindings instead of `ngClass`, `ngStyle` | 21 | `ngclass-to-class`, `ngstyle-to-style` (21.0) |
| `OnPush` is the default: do not write it | 22 | `change-detection-eager`, run by `ng update` to v22 |
| Prefer Signal Forms for new forms | 22 (stable) | none |
| `@Service` instead of `@Injectable({providedIn: 'root'})` for new singletons | 22.1 | `service` (22.1) |

Source: `packages/core/resources/best-practices.md` and `packages/core/schematics/` in angular/angular.

## On-demand migrations: `ng generate @angular/core:<name>`

Recommended order: `standalone` → `control-flow` → `inject` → `signal-inputs` → `outputs` → `signal-queries` →
`self-closing-tag` → `cleanup-unused-imports` → `route-lazy-loading` → (21+) `common-to-standalone`,
`ngclass-to-class`, `ngstyle-to-style` → (22.1+) `service`.

Other names: `signals` (runs the three signal migrations together), `router-testing-module-migration` (21.0).
Docs: <https://angular.dev/reference/migrations>.

Angular CLI side (`ng generate @schematics/angular:<name>`): `refactor-jasmine-vitest` (stable in 22.0),
`ai-config`.

## What `ng update` to v22 does on its own

- `change-detection-eager` adds `ChangeDetectionStrategy.Eager` to every component that relied on the old default:
  a large diff. Warn the owner.
- `strict-templates-default` writes `strictTemplates: false` when nothing was set. It can be removed later.
- `safe-optional-chaining` wraps some expressions in `$safeNavigationMigration()`: code to clean up later.
- CLI: `use-application-builder` (optional, recommended), `migrate-karma-to-vitest` (optional, experimental).

## Angular CLI MCP server (22.3)

Nine tools, all stable: `get_best_practices`, `search_documentation`, `list_projects`, `onpush_zoneless_migration`,
`ai_tutor`, `run_target`, `devserver_start`, `devserver_stop`, `devserver_wait_for_build`.
`find_examples` and `modernize` were removed in April 2026: articles that mention them are out of date.

## Runtime debugging tools (Angular 22+, dev mode only)

The app answers the `devtoolstooldiscovery` window event with two tools: `angular:signal_graph` and
`angular:di_graph`. They do not exist in production builds or before Angular 22. Before 22: the `ng` global in dev
mode (`ng.getComponent`, `ng.getInjector`, `ng.applyChanges`).
